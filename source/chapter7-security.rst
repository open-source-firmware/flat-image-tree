.. SPDX-License-Identifier: GPL-2.0+

.. _chapter-security:

Security
========

Introduction
------------

FIT has robust security features. When enabled, each FIT configuration has
one or more signatures. These protect the configuration and the images it
refers to. The bootloader must check the signatures against a public key which
it has stored elsewhere.

If any configuration fails its signature check, then it must be ignored. Images
must each include a suitable hash node so that they are protected against
modification. Once each image is loaded, its hash must be computed and checked
against the hash in the FIT. The exception is ``filesystem``-type images that
carry a ``dm-verity`` node: their integrity is delegated to the kernel's
dm-verity target rather than verified by the bootloader.

For more information on FIT security, see
`U-Boot's documentation <https://docs.u-boot.org/en/latest/usage/fit/signature.html>`_.
The mechanism is also widely covered in conference talks, some of which are
listed at `elinux.org <https://elinux.org/Boot_Loaders#U-Boot>`_.

Architecture
------------

FIT security uses a two-level scheme: image hashing and configuration signing.

Image hashing
~~~~~~~~~~~~~

Each image node contains one or more hash sub-nodes. Each hash sub-node holds
the algorithm name (e.g. ``sha256``) and the resulting digest of the image
data. The hash covers the image content only, so the loader can verify that the
image data has not been modified after the hash was computed.

Hashing alone does not provide authentication, since an attacker who can modify
the image data can also replace the hash. Authentication comes from the
configuration signature, described next.

Configuration signing
~~~~~~~~~~~~~~~~~~~~~

Each configuration node may contain one or more signature sub-nodes. A
configuration signature covers:

- the configuration node itself (including its references to images),
- each image node referenced by the configuration,
- the hash sub-nodes of those images,
- the ``cipher`` sub-nodes of those images (where present),
- the ``dm-verity`` sub-nodes of those images (where present),
- the OS-request sub-nodes of those images (where present), and
- the root (``/``) node of the FIT.

Because the signature covers the hash sub-nodes, the image data is
transitively protected: any change to the image data invalidates the hash,
and any change to the hash invalidates the configuration signature.

This design means that image data is protected without being directly included
in the configuration signature. The ``data`` property (and related properties
``data-size``, ``data-position`` and ``data-offset``) of image nodes are
explicitly excluded from the signed region, since image-data integrity is already
guaranteed by the image hash.

This two-level design has an important consequence: the same image can appear
in multiple configurations, each with its own signature, without duplicating
the image data or requiring it to be signed multiple times.

Configuration signing compared to image signing
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Signing each image independently is vulnerable to a mix-and-match attack, where
an attacker combines legitimately signed images into a configuration that was
never intended. For example, an attacker could pair a signed kernel with a
different signed devicetree to change the system's behaviour, even though both
images carry valid signatures.

Configuration signing prevents this, because the signature binds a specific
set of images together. A loader that verifies the configuration signature
knows that this exact combination of images was approved by the signer.

Encryption
~~~~~~~~~~

Hashing and signing protect *integrity* and *authenticity*: they let a
consumer detect tampering and confirm that a configuration was approved by a
trusted signer. They do not provide *confidentiality*: by default the image
data in a FIT is readable by anyone who has the FIT.

Where an image payload must be kept secret, the image node may carry a
``cipher`` sub-node so that its data is stored encrypted. The cipher node
records the algorithm, the hint needed to locate the key, and the
initialisation vector (directly or by hint), but never the key itself: a FIT
is not a confidential container, so the key must be provisioned out-of-band
into a trusted store held by the consumer. See :ref:`cipher-nodes` for the
node format.

Encryption is complementary to, and independent of, the integrity scheme:

- The image is encrypted before it is hashed, so the image hash covers the
  ciphertext exactly as it would cover the plaintext of an unencrypted image.
  A consumer shall therefore verify the hash against the stored (encrypted)
  data before decrypting it.
- Since the image hash covers only the ciphertext, the values that control
  decryption must be protected by the configuration signature instead. The
  ``cipher`` node is part of the signed node list (see :ref:`hash_contents`),
  so the algorithm, the key and IV hints and any ``iv`` value are
  authenticated. This matters most for the IV: in CBC mode the first block
  of plaintext is the decrypted first block of ciphertext XORed with the IV,
  so an attacker able to change the IV could alter the first 16 bytes of the
  decrypted image at will without touching the hashed ciphertext.
- For the same reason the configuration signature covers the image node's
  ``data-size-unciphered`` property, whereas ``data-size`` and the other data
  properties are excluded from it. Those properties hold or locate the hashed
  bytes, so the image hash detects any change to them.
  ``data-size-unciphered`` plays no part in the image hash, yet the consumer
  relies on it to recover the plaintext from the decrypted data.

Verification procedure
~~~~~~~~~~~~~~~~~~~~~~

The bootloader verifies a configuration as follows:

#. Locate the configuration's signature node and verify the signature against
   a trusted public key.
#. The signature covers certain FDT nodes and a region of the string table
   (see :ref:`hash_contents` below). Rebuild the list of nodes that should
   have been signed (the root node, the configuration node, each referenced
   image node, its hash sub-nodes, any ``cipher`` or ``dm-verity``
   sub-node and any OS-request sub-nodes) and verify
   that the hash of those nodes
   matches the signature.
#. For each image referenced by the configuration, compute the hash of the
   image data and compare it against the ``value`` in the image's hash
   sub-node. This step may be deferred until the image is actually loaded,
   which can be some time after the configuration is selected.

   For ``filesystem``-type images that carry a ``dm-verity`` child node and
   are being used to launch Linux, the bootloader *may* omit loading the
   image into RAM and skip this hash check entirely. Instead, the bootloader
   shall derive kernel command-line parameters from the ``dm-verity`` node as
   described in :ref:`verity-usage`, delegating integrity verification to the
   kernel's dm-verity target at mount time.

If any step fails, the configuration must be rejected.

.. _hash_contents:

Hash contents
-------------

This section defines exactly which bytes are included when computing the hash
for a signature. A FIT is a flattened devicetree (FDT), so the hash operates
on the FDT binary structure as defined in the Devicetree Specification
[dtspec]_.

The input to the hash is the concatenation of two regions: a set of nodes from
the FDT structure block, followed by a region of the FDT strings block.

Structure block
~~~~~~~~~~~~~~~

The signer and verifier each construct a **node list**: the set of FDT nodes
whose content is included in the hash. For a configuration signature this list
contains:

- the root (``/``) node,
- the configuration node (e.g. ``/configurations/conf-1``),
- each image node referenced by the configuration
  (e.g. ``/images/kernel``, ``/images/fdt-1``),
- the hash sub-nodes of those image nodes
  (e.g. ``/images/kernel/hash-1``, ``/images/fdt-1/hash-1``),
- the cipher sub-node of any encrypted image node (e.g. ``/images/kernel/cipher``),
- the ``dm-verity`` sub-node of any ``filesystem``-type image node that carries one
  (e.g. ``/images/rootfs-1/dm-verity``), and
- any OS-request sub-nodes of those image nodes, i.e. those with a compatible
  string starting with ``vbe,``, whatever the image type
  (e.g. ``/images/kernel/aslr-rand``, see :ref:`os-request-nodes`).

An image node is "referenced by the configuration" if it is named by
any property of the configuration node, except for the following
non-image properties (see :ref:`config_image_refs`):

- ``description`` - textual description of the configuration,
- ``compatible`` - board compatible string(s) used for configuration
  matching,
- ``cmdline`` - command line for the next boot stage, and
- ``load-only`` - marker for configurations without an executable image.

If any other property is not a non-empty stringlist or names an image node
that does not exist under ``/images``, the signer shall not sign the
configuration and the verifier shall reject it.

The signer walks the FDT structure block sequentially and includes or excludes
each token according to the following rules:

``FDT_BEGIN_NODE``
    The token and the node's unit name are included if the node or its parent
    is in the node list.

``FDT_END_NODE``
    Included under the same condition as ``FDT_BEGIN_NODE``.

``FDT_PROP``
    The token, the property length word, the string-table offset word, and the
    property data are all included if the containing node is in the node list
    **and** the property name is not one of the excluded properties: ``data``,
    ``data-size``, ``data-position`` and ``data-offset``. These are excluded
    because image-data integrity is covered by image hashes instead.

``FDT_NOP``
    Included if the containing node is in the node list.

``FDT_END``
    Always included.

Note that the "or its parent" condition in the ``FDT_BEGIN_NODE`` and
``FDT_END_NODE`` rules means that sub-nodes of listed nodes contribute their
structural tokens to the hash, even though they are not themselves in the node
list. For example, the signature sub-nodes of the configuration node have their
``FDT_BEGIN_NODE`` and ``FDT_END_NODE`` tokens included, but their properties
are excluded (since ``FDT_PROP`` requires the node itself to be in the list).

All included bytes are fed into the hash in the order they appear in the
structure block. Padding bytes that are part of the FDT token alignment are
included as they appear.

Strings block
~~~~~~~~~~~~~

The ``hashed-strings`` property in the signature node records the start offset
and size of the region of the FDT strings block that is hashed. The start is
normally 0 (the beginning of the strings block). Only property names that
are referenced by the signed nodes need to appear in this region; the signer
must ensure that the region is large enough to cover them.

After hashing the structure-block regions, the hash algorithm continues with
the strings-block region to produce the final digest.

Image hashing
~~~~~~~~~~~~~

For image hash nodes (``/images/image-name/hash-1``), the hash is computed
over the image's ``data`` property value only (i.e. the raw image content,
not any FDT metadata). The algorithm is given by the hash node's ``algo``
property and the resulting digest is stored in its ``value`` property.

Worked example
~~~~~~~~~~~~~~

This section walks through a concrete FIT to show exactly which bytes are
included in a configuration signature hash.

Source
^^^^^^

Consider the following minimal FIT source::

    / {
        description = "Example FIT";
        #address-cells = <1>;

        images {
            kernel {
                data = /incbin/("vmlinuz");
                type = "kernel";
                arch = "arm64";
                os = "linux";
                compression = "none";
                load = <0x40000000>;
                entry = <0x40000000>;
                hash-1 {
                    algo = "sha256";
                };
            };
            fdt-1 {
                data = /incbin/("board.dtb");
                type = "flat_dt";
                arch = "arm64";
                compression = "none";
                hash-1 {
                    algo = "sha256";
                };
            };
        };
        configurations {
            default = "conf-1";
            conf-1 {
                description = "Boot Linux";
                compatible = "vendor,board";
                kernel = "kernel";
                fdt = "fdt-1";
                signature-1 {
                    algo = "sha256,rsa2048";
                    key-name-hint = "dev";
                };
            };
        };
    };

After signing
^^^^^^^^^^^^^

During signing, the signer adds a ``value`` property to each hash node
containing the image digest, and adds ``value``, ``hashed-nodes``,
``hashed-strings`` and other properties to the signature node. The
resulting FIT looks like this::

    / {
        description = "Example FIT";
        timestamp = <0x67d96bac>;
        #address-cells = <1>;

        images {
            kernel {
                data = <...kernel data...>;
                type = "kernel";
                arch = "arm64";
                os = "linux";
                compression = "none";
                load = <0x40000000>;
                entry = <0x40000000>;
                hash-1 {
                    algo = "sha256";
                    value = <...32-byte SHA-256 digest of kernel data...>;
                };
            };
            fdt-1 {
                data = <...devicetree data...>;
                type = "flat_dt";
                arch = "arm64";
                compression = "none";
                hash-1 {
                    algo = "sha256";
                    value = <...32-byte SHA-256 digest of devicetree data...>;
                };
            };
        };
        configurations {
            default = "conf-1";
            conf-1 {
                description = "Boot Linux";
                compatible = "vendor,board";
                kernel = "kernel";
                fdt = "fdt-1";
                signature-1 {
                    algo = "sha256,rsa2048";
                    key-name-hint = "dev";
                    value = <...256-byte RSA-2048 signature...>;
                    hashed-nodes = "/", "/configurations/conf-1",
                        "/images/kernel", "/images/kernel/hash-1",
                        "/images/fdt-1", "/images/fdt-1/hash-1";
                    hashed-strings = <0x00000000 0x000000d4>;
                    timestamp = <0x67d96bac>;
                    signer-name = "mkimage";
                    signer-version = "2025.04-rc3";
                };
            };
        };
    };

Node list
^^^^^^^^^

For the configuration signature ``/configurations/conf-1/signature-1``, the
node list is:

- ``/``
- ``/configurations/conf-1``
- ``/images/kernel``
- ``/images/kernel/hash-1``
- ``/images/fdt-1``
- ``/images/fdt-1/hash-1``

What is hashed
^^^^^^^^^^^^^^

The following shows the signed FIT with **bold** indicating the parts that are
included in the configuration signature hash. Lines in normal weight are not
hashed. Note that node braces (``{`` and ``}``) represent ``FDT_BEGIN_NODE``
and ``FDT_END_NODE`` tokens respectively; these are included whenever the node
or its parent is in the node list.

.. parsed-literal::

   **/ {**
       **description = "Example FIT";**
       **timestamp = <0x67d96bac>;**
       **#address-cells = <1>;**

       **images {**
           **kernel {**
               data = <...kernel data...>;
               **type = "kernel";**
               **arch = "arm64";**
               **os = "linux";**
               **compression = "none";**
               **load = <0x40000000>;**
               **entry = <0x40000000>;**
               **hash-1 {**
                   **algo = "sha256";**
                   **value = <...32-byte SHA-256 digest...>;**
               **};**
           **};**
           **fdt-1 {**
               data = <...devicetree data...>;
               **type = "flat_dt";**
               **arch = "arm64";**
               **compression = "none";**
               **hash-1 {**
                   **algo = "sha256";**
                   **value = <...32-byte SHA-256 digest...>;**
               **};**
           **};**
       **};**
       **configurations {**
           default = "conf-1";
           **conf-1 {**
               **description = "Boot Linux";**
               **compatible = "vendor,board";**
               **kernel = "kernel";**
               **fdt = "fdt-1";**
               **signature-1 {**
                   algo = "sha256,rsa2048";
                   key-name-hint = "dev";
                   value = <...256-byte RSA-2048 signature...>;
                   hashed-nodes = "/", "/configurations/conf-1", ...;
                   hashed-strings = <0x00000000 0x000000d4>;
                   timestamp = <0x67d96bac>;
                   signer-name = "mkimage";
                   signer-version = "2025.04-rc3";
               **};**
           **};**
       **};**
   **};**

   Strings block:
   **description\\0**
   **timestamp\\0**
   **#address-cells\\0**
   **type\\0**
   **arch\\0**
   **os\\0**
   **compression\\0**
   **load\\0**
   **entry\\0**
   **algo\\0**
   **value\\0**
   **compatible\\0**
   **kernel\\0**
   **fdt\\0**
   default\\0
   padding\\0

Key points to note:

- The ``data`` properties of both image nodes are excluded since image-data
  integrity is verified separately through the hash nodes.
- The ``default`` property of the ``configurations`` node is not hashed because
  that node is not in the node list (only its parent ``/`` is). This is safe
  because the bootloader selects a configuration by its own logic, not by
  trusting the default.
- All properties of ``signature-1`` are excluded because that node is not in the
  node list. Its braces are included because its parent ``conf-1`` is. This is
  safe because the signature itself is verified against a trusted public key,
  not by hashing.
- The ``images`` and ``configurations`` nodes have no properties of their own,
  but their braces are included because their parent ``/`` is in the node list.
  This serves as a structural sanity check, ensuring that an attacker cannot
  inject unexpected nodes into the tree without detection.
- The strings-block region contains the property name strings referenced by the
  hashed nodes. Although the string-table offset in each ``FDT_PROP`` token is
  hashed, the string at that offset must also be protected; otherwise an
  attacker could rename a property (e.g. changing ``algo`` to something
  unrecognised) to trick the bootloader into skipping verification. The hashed
  region should therefore always start at offset 0.

The complete byte sequence (structure-block regions plus strings-block region)
is hashed with SHA-256. The resulting digest is then signed with the RSA-2048
private key to produce the signature ``value``.

Worked example with an encrypted image
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This example shows how the configuration signature covers an encrypted image.
It starts from the source of the first example, with one change: the kernel
node gains a ``cipher`` sub-node (see :ref:`cipher-nodes`)::

    kernel {
        data = /incbin/("vmlinuz");
        type = "kernel";
        arch = "arm64";
        os = "linux";
        compression = "none";
        load = <0x40000000>;
        entry = <0x40000000>;
        hash-1 {
            algo = "sha256";
        };
        cipher {
            algo = "aes256";
            key-name-hint = "kernel-key";
        };
    };

The ``cipher`` node gives neither ``iv-name-hint`` nor ``iv``, so the
producer generates a random IV and stores it in ``iv``. The producer encrypts
the kernel data before hashing it, so ``data`` holds the ciphertext and the
hash ``value`` is the digest of the ciphertext. It also adds
``data-size-unciphered`` to record the size of the plaintext. The FIT is then
signed as in the first example, but over different data, so the signature
node's ``value``, ``hashed-nodes`` and ``hashed-strings`` all differ from the
ones shown there.

The node list gains the cipher node:

- ``/``
- ``/configurations/conf-1``
- ``/images/kernel``
- ``/images/kernel/hash-1``
- ``/images/kernel/cipher``
- ``/images/fdt-1``
- ``/images/fdt-1/hash-1``

The other nodes are hashed as in the first example. The signed kernel node is
hashed as follows, using the same notation:

.. parsed-literal::

   **kernel {**
       data = <...encrypted kernel data...>;
       **data-size-unciphered = <...size of the unencrypted kernel...>;**
       **type = "kernel";**
       **arch = "arm64";**
       **os = "linux";**
       **compression = "none";**
       **load = <0x40000000>;**
       **entry = <0x40000000>;**
       **hash-1 {**
           **algo = "sha256";**
           **value = <...32-byte SHA-256 digest of the encrypted data...>;**
       **};**
       **cipher {**
           **algo = "aes256";**
           **key-name-hint = "kernel-key";**
           **iv = <...16-byte IV generated by the producer...>;**
       **};**
   **};**

The strings-block region must also cover the property names
``data-size-unciphered``, ``key-name-hint`` and ``iv``, since hashed nodes now
use them.

Key points to note:

- The ciphertext in ``data`` is excluded, as before. It is protected by
  ``hash-1``, whose digest is computed over the encrypted data.
- ``data-size-unciphered`` is hashed, since it is not one of the excluded data
  properties and the image hash does not cover it.
- Every property of the ``cipher`` node is hashed, including the generated
  ``iv``, so none of the values that control decryption can be changed
  without invalidating the signature.

.. sectionauthor:: Simon Glass <sjg@chromium.org>
