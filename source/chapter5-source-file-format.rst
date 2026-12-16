.. SPDX-License-Identifier: GPL-2.0+

.. _chapter-source-file-format:

Flattened Image Tree (FIT) Format
=================================

Introduction
------------

FIT consists of a devicetree blob with nodes and properties following a certain
schema. Therefore this document defines FIT by providing FDT (Flat Device Tree)
bindings. These describe the final form of the FIT at the moment when it is
used. The user perspective may be simpler, as some of the properties (like
timestamps and hashes) are filled in automatically by available tooling, such
as `mkimage`.

To avoid confusion with the :index:`kernel FDT <pair: kernel; FDT>` the following
naming convention is used:

FIT
    Flattened Image Tree

    FIT is formally a flattened devicetree (in the libfdt meaning), which
    conforms to bindings defined in this document.

:index:`.its`
    image tree source

:index:`.fit`
    flattened image tree blob

    This was previously known as :index:`.itb` but has been renamed to `.fit`.

Image-building procedure
~~~~~~~~~~~~~~~~~~~~~~~~

The following picture shows how the FIT is prepared. Input consists of
image source file (.its) and a set of data files. Image is created with the
help of standard :index:`U-Boot mkimage <pair: U-Boot; mkimage>` tool which in
turn uses dtc (device tree compiler) to produce image tree blob (.fit). The
resulting .fit file is the actual binary of a new FIT::

    tqm5200.its
    +
    vmlinux.bin.gz     mkimage + dtc               xfer to target
    eldk-4.2-ramdisk  --------------> tqm5200.fit --------------> boot
    tqm5200.dtb                          /|\
                                          |
                                     'new FIT'

Steps:

#. Create .its file, automatically filled-in properties are omitted

#. Call :index:`mkimage` tool on .its file

#. mkimage calls dtc to create .fit image and assures that
   missing properties are added

#. .fit (new FIT) is uploaded onto the target and used therein


Unique identifiers
~~~~~~~~~~~~~~~~~~

To identify FIT sub-nodes representing images, hashes, configurations (which
are defined in the following sections), the "unit name" of the given sub-node
is used as its identifier as it assures uniqueness without additional
checking required.

.. index:: External data

.. _ExternalData:

External data
~~~~~~~~~~~~~

FIT is normally built initially with image data in the 'data' property of each
image node. It is also possible for this data to reside outside the FIT itself.
This allows the 'FDT' part of the FIT to be quite small, so that it can be
loaded and scanned without loading a large amount of data. Then when an image is
needed it can be loaded from an external source.

External FITs use 'data-offset' or 'data-position' instead of 'data'.

The :index:`mkimage` tool can convert a FIT to use external data using the `-E`
argument, optionally using `-p` to specific a fixed position.

It is often desirable to align each image to a block size or cache-line size
(e.g. 512 bytes), so that there is no need to copy it to an
:index:`aligned address` when reading the image data. The mkimage tool provides
a `-B` argument to support this.

Root-node properties
--------------------

The root node of the FIT should have the following layout::

    / o image-tree
        |- description = "image description"
        |- timestamp = <12399321>
        |- #address-cells = <1>
        |
        o images
        | |
        | o image-1 {...}
        | o image-2 {...}
        | ...
        |
        o configurations
          |- default = "conf-1"
          |
          o conf-1 {...}
          o conf-2 {...}
          ...

Optional property
~~~~~~~~~~~~~~~~~

description
    Textual description of the FIT

Mandatory property
~~~~~~~~~~~~~~~~~~

:index:`timestamp`
    Last image modification time being counted in seconds since
    1970-01-01 00:00:00 - to be automatically calculated by mkimage tool.

Conditionally mandatory property
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

:index:`#address-cells`
    Number of 32bit cells required to represent entry and
    load addresses supplied within sub-image nodes. May be omitted when no
    entry or load addresses are used.

Mandatory nodes
~~~~~~~~~~~~~~~

:index:`images`
    This node contains a set of sub-nodes, each of them representing
    single component sub-image (like :index:`kernel`, :index:`ramdisk`, etc.).
    At least one sub-image is required.

:index:`configurations`
    Contains a set of available configuration nodes and
    defines a default configuration.


'/images' node
--------------

This node is a container node for component sub-image nodes. Each sub-node of
the '/images' node should have the following layout::

    o image-1
        |- description = "component sub-image description"
        |- data = /incbin/("path/to/data/file.bin")
        |- type = "sub-image type name"
        |- arch = "ARCH name"
        |- os = "OS name"
        |- compression = "compression name"
        |- load = <00000000>
        |- entry = <00000000>
        |
        o hash-1 {...}
        o hash-2 {...}
        o dm-verity {...}
        o cipher {...}
        o logo {...}
        o os-info {...}
        o aslr-rand {...}
        ...

Mandatory properties
~~~~~~~~~~~~~~~~~~~~

description
    Textual description of the component sub-image

:index:`type`
    Name of component sub-image type. Supported types are:

    ====================  ==================
    Sub-image type        Meaning
    ====================  ==================
    invalid               Invalid Image
    aisimage              Davinci AIS image
    amlimage              Amlogic Boot Image
    atmelimage            ATMEL ROM-Boot Image
    copro                 Coprocessor Image
    fdt_legacy            legacy Image with Flat Device Tree
    filesystem            Filesystem Image
    firmware              Firmware
    firmware_ivt          Firmware with HABv4 IVT
    flat_dt               Flat Device Tree
    fpga                  FPGA Device Image (bitstream file, vendor specific)
    gpimage               TI Keystone SPL Image
    imx8image             NXP i.MX8 Boot Image
    imx8mimage            NXP i.MX8M Boot Image
    imximage              Freescale i.MX Boot Image
    kernel                Kernel Image
    kernel_noload         Kernel Image (no loading done)
    kwbimage              Kirkwood Boot Image
    logo                  Logo or other graphical image
    lpc32xximage          LPC32XX Boot Image
    mtk_image             MediaTek BootROM loadable Image
    multi                 Multi-File Image
    mxsimage              Freescale MXS Boot Image
    omapimage             TI OMAP SPL With GP CH
    pblimage              Freescale PBL Boot Image
    pmmc                  TI Power Management Micro-Controller Firmware
    ramdisk               RAMDisk Image
    rkimage               Rockchip Boot Image
    rksd                  Rockchip SD Boot Image
    rkspi                 Rockchip SPI Boot Image
    script                Script
    sfspl                 StarFive SPL Image
    socfpgaimage          Altera SoCFPGA CV/AV preloader
    socfpgaimage_v1       Altera SoCFPGA A10 preloader
    spkgimage             Renesas SPKG Image
    standalone            Standalone Program
    stm32image            STMicroelectronics STM32 Image
    stm32imagev2          STMicroelectronics STM32 Image V2.0
    sunxi_egon            Allwinner eGON Boot Image
    sunxi_toc0            Allwinner TOC0 Boot Image
    tee                   Trusted Execution Environment Image
    tfa-bl31              Trusted Firmware-A BL31 Image
    ublimage              Davinci UBL image
    vybridimage           Vybrid Boot Image
    x86_setup             x86 setup.bin
    zynqimage             Xilinx Zynq Boot Image
    zynqmpbif             Xilinx ZynqMP Boot Image (bif)
    zynqmpimage           Xilinx ZynqMP Boot Image
    ====================  ==================

compression
    :index:`Compression` used by included data. If no compression is used, the
    compression property should be set to "none". If the data is compressed but
    it should not be uncompressed by the loader
    (e.g. :index:`compressed ramdisk <pair: ramdisk; compressed`), this
    should also be set to "none".

    Supported compression types are:

    ====================  ==================
    Compression type      Meaning
    ====================  ==================
    none                  uncompressed
    bzip2                 bzip2 compressed
    gzip                  gzip compressed
    lz4                   lz4 compressed
    lzma                  lzma compressed
    lzo                   lzo compressed
    zstd                  zstd compressed
    ====================  ==================

Conditionally mandatory properties
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

data
    Path to the external file which contains this node's binary data. Within
    the FIT this is the contents of the file. This is mandatory unless
    :index:`external data` is used or ``image-data`` is provided.

.. _prop_image_data:

image-data
    Unit name of another image node under ``/images`` whose binary data
    this node shares. This is a directive for the FIT producer
    (e.g. mkimage); when present, the producer arranges for both nodes
    to reference the same data (e.g. identical ``data-offset`` and
    ``data-size`` in external-data mode). In an authored FIT the node
    does not include ``data``, ``data-offset``, ``data-position`` or
    ``data-size`` - these are filled in by the producer. In a resolved
    FIT the property is retained alongside the data properties, as a
    record of the sharing relationship for tools that further process
    the FIT.

    The target node must not itself have an ``image-data`` property;
    chains of references are not permitted.

    No other properties are inherited from the source node; all metadata
    must be set explicitly. See `Shared image data`_ for details and an
    example.

data-size
    Size of the data in bytes. This is mandatory if :index:`external data` is
    used.

data-offset
    Offset of the data in a separate image store. The image store is placed
    immediately after the last byte of the device tree binary, aligned to a
    4-byte boundary. This is mandatory if :index:`external data` is used, with an offset.

data-position
    Machine address at which the data is to be found. This is a fixed address
    not relative to the loading of the FIT. This is mandatory if
    :index:`external data` is used with a fixed address.

data-size-unciphered
    Size in bytes of the image's unencrypted (plaintext) data. In a resolved
    FIT this is mandatory when the image node has a ``cipher`` sub-node (see
    `Cipher nodes`_): in that case ``data`` holds padded ciphertext that is
    larger than the plaintext, and the consumer uses this value to recover
    the original data after decryption. The producer adds this property when
    it encrypts the data. Its presence tells a producer that the data is
    already encrypted (for example when re-processing a resolved FIT), so an
    authored FIT whose data is still plaintext shall not carry it. Unlike the
    ``data`` properties above, this property is covered by the configuration
    signature.

os
    :index:`OS` name, mandatory for types "kernel". Valid OS names are:

    ====================  ==================
    OS name               Meaning
    ====================  ==================
    invalid               Invalid OS
    4_4bsd                4_4BSD
    arm-trusted-firmware  ARM Trusted Firmware
    dell                  Dell
    efi                   EFI Firmware
    elf                   ELF Image
    esix                  Esix
    freebsd               FreeBSD
    integrity             INTEGRITY
    irix                  Irix
    linux                 Linux
    ncr                   NCR
    netbsd                NetBSD
    openbsd               OpenBSD
    openrtos              OpenRTOS
    opensbi               RISC-V OpenSBI
    ose                   Enea OSE
    plan9                 Plan 9
    psos                  pSOS
    qnx                   QNX
    rtems                 RTEMS
    sco                   SCO
    solaris               Solaris
    svr4                  SVR4
    tee                   Trusted Execution Environment
    u-boot                U-Boot
    vxworks               VxWorks
    ====================  ==================

arch
    :index:`Architecture` name, mandatory for types: "standalone", "kernel",
    "firmware", "ramdisk" and "fdt". Valid architecture names are:

    ====================  ==================
    Architecture type     Meaning
    ====================  ==================
    invalid               Invalid ARCH
    alpha                 Alpha
    arc                   ARC
    arm64                 AArch64
    arm                   ARM
    avr32                 AVR32
    blackfin              Blackfin
    ia64                  IA64
    m68k                  M68K
    microblaze            MicroBlaze
    mips64                MIPS 64 Bit
    mips                  MIPS
    nds32                 NDS32
    nios2                 NIOS II
    or1k                  OpenRISC 1000
    powerpc               PowerPC
    ppc                   PowerPC
    riscv                 RISC-V
    s390                  IBM S390
    sandbox               Sandbox
    sh                    SuperH
    sparc64               SPARC 64 Bit
    sparc                 SPARC
    x86_64                AMD x86_64
    x86                   Intel x86
    xtensa                Xtensa
    ====================  ==================

entry
    Entry point address, address size is determined by
    '#address-cells' property of the root node.

    A FIT image's data may itself be an executable container, such as
    an ELF or PE binary, in which case the container carries its own
    entry point. When ``entry`` is omitted the bootloader determines
    the entry point as follows: if the image data is an ELF or PE
    binary (or another container the bootloader recognises) it may
    parse the container and use the entry point recorded inside it;
    otherwise, as a fallback, the entry point is assumed to be equal
    to the effective load address, so execution starts at the first
    instruction of the loaded image.

    Producers requiring a specific entry point shall set the ``entry``
    property explicitly rather than relying on container parsing.

.. _prop_load:

load
    Load address, address size is determined by '#address-cells'
    property of the root node.

    When omitted, the bootloader chooses an effective load address
    appropriate for the image type and target platform (e.g. a free,
    suitably-aligned region of RAM). If the bootloader cannot
    determine a suitable load address, it shall refuse to boot the
    image.

    The bootloader is allowed, but not required, to use the image
    data address (the location of the image's data bytes - whether
    inline via ``data``, in an attached store via ``data-offset`` or
    at a fixed address via ``data-position``) as the load address.
    Producers requiring a specific address shall set the ``load``
    property explicitly. Image producers shall not rely on a
    particular fallback address being chosen by the bootloader;
    doing so creates a hidden coupling between the FIT layout and
    runtime behaviour, which breaks for inline FITs (where data
    alignment is constrained by the FDT structure) and for external
    FITs whose placement may vary.

:index:`compatible`
    Compatible method for loading image.
    Mandatory for types: "fpga", and images that do not specify a load address.
    Supported compatible methods:

    ==========================  =========================================
    Compatible string           Meaning
    ==========================  =========================================
    u-boot,fpga-legacy          Generic fpga loading routine.
    u-boot,zynqmp-fpga-ddrauth  Signed non-encrypted FPGA bitstream for
                                Xilinx Zynq UltraScale+ (ZymqMP) device.
    u-boot,zynqmp-fpga-enc      Encrypted FPGA bitstream for Xilinx Zynq
                                UltraScale+ (ZynqMP) device.
    ==========================  =========================================

    .. note::
       For fdt images, the node should not have a compatible for the model.
       The compatible here is not derived from the fdt, nor is it used to identify
       the fdt. Such usage belongs in the configuration node.

.. _prop_phase:

:index:`phase`
    :index:`U-Boot phase <pair: U-Boot; phase>` for which the image is intended.

    "spl"
        image is an SPL image

    "u-boot"
        image is a U-Boot image

Optional nodes
~~~~~~~~~~~~~~

hash-1
    Each hash sub-node represents a separate hash or checksum
    calculated for node's data according to specified algorithm.

signature-1
    Each signature sub-node represents a separate signature
    calculated for node's data according to specified algorithm.

dm-verity
    For images of type ``filesystem``, this sub-node carries dm-verity
    Merkle-tree metadata so that the bootloader can construct kernel
    command-line parameters for integrity-verified boot.
    See `dm-verity nodes`_.

cipher
    Describes how this image's data is encrypted, so that a consumer holding
    the right key can decrypt it. See `Cipher nodes`_.

logo
    Contains information about the logo image. See :ref:`logos`.

os-info
    Contains information about the OS image, to help identify it. This
    can be useful for displaying a menu for the user. The information is
    generally only useful for image nodes which contain an OS.

OS requests
    For images of type ``kernel`` or ``kernel_noload``,
    each sub-node whose compatible string starts with ``vbe,``
    asks the bootloader to provide information, such as random seeds,
    to the OS when it boots.
    See `OS-request nodes`_.

.. index:: Hash nodes

Hash nodes
----------

::

    o hash-1
        |- algo = "hash or checksum algorithm name"
        |- value = [hash or checksum value]

Mandatory properties
~~~~~~~~~~~~~~~~~~~~

algo
    :index:`Algorithm` name. Supported algorithms and their value sizes are:

    ==================== ============ =========================================
    Sub-image type       Size (bytes) Meaning
    ==================== ============ =========================================
    crc16-ccitt          2            Cyclic Redundancy Check 16-bit
                                      (Consultative Committee for International
                                      Telegraphy and Telephony)
    crc32                4            Cyclic Redundancy Check 32-bit
    md5                  16           Message Digest 5 (MD5)
    sha1                 20           Secure Hash Algorithm 1 (SHA1)
    sha256               32           Secure Hash Algorithm 2 (SHA256)
    sha384               48           Secure Hash Algorithm 2 (SHA384)
    sha512               64           Secure Hash Algorithm 2 (SHA512)
    ==================== ============ =========================================

value
    Actual checksum or hash value.

Image-signature nodes
---------------------

::

    o signature-1
        |- algo = "algorithm name"
        |- key-name-hint = "key name"
        |- value = [hash or checksum value]


Mandatory properties
~~~~~~~~~~~~~~~~~~~~

_`FIT Algorithm`:

algo
    :index:`Algorithm` name. Supported algorithms and their value sizes are
    shown below. Note that the hash is specified separately from the signing
    algorithm, so it is possible to mix and match any SHA algorithm with any
    signing algorithm. The size of the signature relates to the signing
    algorithm, not the hash, since it is the hash that is signed.

    ==================== ============ =========================================
    Sub-image type       Size (bytes) Meaning
    ==================== ============ =========================================
    sha1,rsa2048         256          SHA1 hash signed with 2048-bit
                                      Rivest–Shamir–Adleman algorithm
    sha1,rsa3072         384          SHA1 hash signed with 3072-bit RSA
    sha1,rsa4096         512          SHA1 hash signed with 4096-bit RSA
    sha1,ecdsa256        32           SHA1 hash signed with 256-bit  Elliptic
                                      Curve Digital Signature Algorithm
    sha256,...
    sha384,...
    sha512,...
    ==================== ============ =========================================

key-name-hint
    Name of key to use for signing. The keys will normally be in
    a single directory (parameter -k to mkimage). For a given key <name>, its
    private key is stored in <name>.key and the certificate is stored in
    <name>.crt.

sign-images
    *Deprecated.* An unsorted list of property names on the parent
    configuration node identifying the images to sign. New FITs shall
    omit this property. The signer and verifier instead derive the
    set of referenced images automatically from the configuration's
    image references as described in :ref:`hash_contents`. This
    auto-discovery covers every image referenced by the configuration
    without requiring producers to keep the list in sync.

    Tools should ignore ``sign-images`` if present and apply the
    auto-discovery rule unconditionally. A future revision of this
    specification may remove the property entirely.

The following properties are added as part of signing, and are mandatory:

value
    Actual signature value. This is added by mkimage.

hashed-nodes
    An unsorted list of nodes which were :index:`hashed <pair: nodes; hashed>`
    by the signer. Each is a string - the full path to node. Since this
    property is not itself protected by a hash, it serves only as a hint for
    the signer and must not be relied upon by the loader for validation
    purposes. A typical value might be::

	hashed-nodes = "/", "/configurations/conf-1", "/images/kernel",
	    "/images/kernel/hash-1", "/images/fdt-1",
	    "/images/fdt-1/hash-1";

hashed-strings
    The start and size of the :index:`string <pair: strings; hashed>` region of
    the FIT that was hashed. The start is normally 0, indicating the first byte
    of the string table. The size indicates the number of bytes hashed as part
    of signing.

The following properties are added as part of signing, and are optional:

timestamp
    Time when image was signed (standard Unix time_t format)

signer-name
    Name of the signer (e.g. "mkimage")

signer-version
    Version string of the signer (e.g. "2013.01")

comment
    Additional information about the signer or image

padding
    The padding algorithm, it may be pkcs-1.5 or pss,
    if no value is provided we assume pkcs-1.5


.. index:: dm-verity nodes

.. _dm-verity-nodes:

dm-verity nodes
---------------

Image nodes whose type is ``filesystem`` may contain an optional ``dm-verity``
child node. The bootloader uses this metadata to construct ``dm-mod.create``
and ``dm-mod.waitfor`` kernel command-line parameters so that the kernel can set
up a `dm-verity
<https://docs.kernel.org/admin-guide/device-mapper/verity.html>`_ integrity
target over the corresponding block device at boot.

See :ref:`verity-usage` for details on how a bootloader should translate these
properties into kernel command-line parameters.

::

    o dm-verity
        |- data-block-size = <data block size in bytes>
        |- hash-block-size = <hash block size in bytes>
        |- num-data-blocks = <number of data blocks>
        |- hash-start-block = <hash tree start block>
        |- algo = "hash algorithm name"
        |- digest = [root hash bytes]
        |- salt = [salt bytes]

The property names are intentionally aligned with the `dm-verity construction
parameters <https://docs.kernel.org/admin-guide/device-mapper/verity.html>`_
defined by the Linux kernel. The ``<version>`` parameter is always ``1``, and
``<dev>`` / ``<hash_dev>`` both implicitly refer to the ``/dev/fitN`` block
device that the Linux uImage.FIT block driver creates for this sub-image.

Mandatory properties
~~~~~~~~~~~~~~~~~~~~

data-block-size
    The block size on the data device in bytes. Each block corresponds to one
    digest in the hash tree. Must be a power of two and at least 512;
    typically 4096.

hash-block-size
    The size of a hash block in bytes. Must be a power of two and at least 512;
    typically 4096.

num-data-blocks
    The number of data blocks on the data device. This corresponds to the
    ``<num_data_blocks>`` dm-verity parameter and the value reported by
    ``veritysetup format``.

hash-start-block
    Offset in ``hash-block-size``-sized blocks from the start of the sub-image
    to the root block of the hash tree. Corresponds to the
    ``<hash_start_block>`` dm-verity parameter.

algo
    The cryptographic hash algorithm used for dm-verity, e.g. ``"sha256"``.

digest
    The root hash of the dm-verity Merkle tree, stored as a raw byte array.
    The length must match the output size of ``algo``.

salt
    Salt value, stored as a raw byte array.

Optional properties
~~~~~~~~~~~~~~~~~~~

restart-on-corruption
    Boolean. Restart the system when a corrupted block is discovered.
    Corresponds to ``restart_on_corruption``.

panic-on-corruption
    Boolean. Panic the system when a corrupted block is discovered. Not
    compatible with ``restart-on-corruption``. Corresponds to
    ``panic_on_corruption``.

restart-on-error
    Boolean. Restart the system when an I/O error is detected. Corresponds to
    ``restart_on_error``.

panic-on-error
    Boolean. Panic the system when an I/O error is detected. Not compatible
    with ``restart-on-error``. Corresponds to ``panic_on_error``.

check-at-most-once
    Boolean. Verify data blocks only the first time they are read, reducing
    overhead on constrained systems at the cost of not detecting online
    tampering. Corresponds to ``check_at_most_once``.

When none of the error-handling properties are present, the kernel default
behaviour (return I/O error) applies.

Additional optional parameters defined by the kernel's `dm-verity target
<https://docs.kernel.org/admin-guide/device-mapper/verity.html>`_ may be added
as properties in future revisions of this specification.

These values correspond to the parameters passed to ``dm-mod.create`` on the
kernel command line (see :ref:`verity-usage`).

Both the filesystem payload data and the dm-verity Merkle-tree hash data are
expected to reside inside the same sub-image.

.. index:: Cipher nodes

.. _cipher-nodes:

Cipher nodes
------------

An image node may contain a ``cipher`` sub-node describing how the image data
is encrypted, allowing a consumer that holds the right key to decrypt it.
Unlike hash sub-nodes, the cipher sub-node is not numbered, so an image node
has at most one.
Encryption provides *confidentiality* for the image payload only; it does not
provide authentication. Integrity and authenticity continue to come from the
image hash and the configuration signature (see :ref:`chapter-security`).

::

    o cipher
        |- algo = "encryption algorithm name"
        |- key-name-hint = "key name"
        |- iv-name-hint = "IV name"
        |- iv = [initialisation vector bytes]

When the ``cipher`` sub-node is present, the producer encrypts the image data.
In the resolved FIT the image node's ``data`` (or its external-data
equivalent) holds the *ciphertext* instead of the plaintext, and the image
node carries a ``data-size-unciphered`` property giving the size of the
original plaintext.

Mandatory properties
~~~~~~~~~~~~~~~~~~~~

algo
    :index:`Encryption algorithm <pair: encryption; algorithm>` name. The
    ``algo`` value is the sole identifier of the encryption scheme: it fully
    determines the cipher, key length, mode of operation, IV size and
    padding. There is no separate property for the mode or any other
    parameter. The algorithms currently defined by this specification, with
    their key sizes, are:

    ==================== ============ =========================================
    Algorithm            Key (bytes)  Meaning
    ==================== ============ =========================================
    aes128               16           AES-128 in CBC mode
    aes192               24           AES-192 in CBC mode
    aes256               32           AES-256 in CBC mode
    ==================== ============ =========================================

    This list is not closed: future revisions of this specification may
    define further algorithms, so a consumer must treat an unrecognised
    ``algo`` as an error (and therefore reject the image) rather than
    assuming the data is unencrypted.

    The three algorithms above use the Cipher Block Chaining (CBC) mode of
    operation with a 16-byte initialisation vector and PKCS#7 padding.
    Because the padding rounds the ciphertext up to a whole number of
    16-byte blocks, the plaintext size is recorded separately in
    ``data-size-unciphered``. A scheme that needs a different mode, IV size
    or padding (for example an AEAD mode such as AES-GCM) is added as a new
    ``algo`` value rather than by introducing further properties.

key-name-hint
    Name of the key used to encrypt the image. This is only a hint that lets
    the FIT producer and consumer locate the key material; it is not the key.
    The key itself is **not** stored in the FIT. A FIT is not a confidential
    container, so the decryption key must be provisioned out-of-band into a
    trusted, secret store held by the consumer (for example a key built into
    the bootloader). How that store is organised, and how the hint is mapped
    to a key, is consumer-defined and outside the scope of this
    specification.

Conditionally mandatory properties
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

iv-name-hint
    Name of the :index:`initialisation vector` (IV) to use. Like
    ``key-name-hint`` this is only a hint used to locate the IV in the
    consumer's trusted store. This is mandatory in a resolved FIT unless
    ``iv`` is present. A producer given this property encrypts with the IV
    it names.

iv
    The raw initialisation vector, as a byte array whose length matches the
    cipher's block size (16 bytes for AES). The IV is not secret, so it may
    be carried in the FIT. This is mandatory in a resolved FIT unless
    ``iv-name-hint`` is present. A producer given this property encrypts with
    exactly this IV. A producer given neither property generates a fresh,
    random IV and stores it here.

The two properties are alternative ways of providing the IV, and a resolved
FIT carries at least one of them so that the consumer can obtain the IV
needed to decrypt the data. If a ``cipher`` node carries both, ``iv`` shall
hold the same IV that ``iv-name-hint`` names, since a consumer may take the
IV from either property; a producer shall reject a node in which the two
differ. An authored FIT may omit both, in which case the producer generates
a random IV and records it in ``iv``.

Two different plaintexts should not be encrypted with the same key and IV:
with the AES-CBC algorithms above, reusing an IV reveals whether, and for how
many 16-byte blocks, the two plaintexts start with identical data. An IV
located through ``iv-name-hint`` is a fixed value in the consumer's store,
shared by every image encrypted with it. For images whose content changes
from one build to the next, a random IV generated by the producer avoids
this. Image nodes that share a single ciphertext (see
`Sharing encrypted image data`_) are not affected, since they use one
combination of plaintext, key and IV.

Because the ``cipher`` node is included in the configuration signature (see
:ref:`hash_contents`), its ``algo``, ``key-name-hint``, ``iv-name-hint`` and
``iv`` values are authenticated, even though the key itself is not part of
the FIT.

.. _logos:

Logo node
---------

This node is mandatory for images of type 'logo'.

Graphical logos can be used in boot menus to provide a visual indication of
what is being booted. Logos are stored within the FIT as images, referred to
by the :ref:`logos_prop` property in the configuration node.

For the image, compression may be used, but if the file format itself supports
compression this is not recommended.

The 'logo' node has the following structure::

    o logo
       |- format = "image/bmp";
       |- background = "dark";


Mandatory properties
~~~~~~~~~~~~~~~~~~~~

:index:`format`
    IANA media type [mediatypes]_ of the graphical image. This must be provided
    for images of type :index:`logo`. See :ref:`logos`.

    The following formats are defined. Support for logos is optional. If logos
    are supported, BMP must be supported. Other formats are optional.

    ==============  =========  =====================================
    Media type      Support    Meaning
    ==============  =========  =====================================
    image/bmp       Mandatory  Windows bitmap; see [windowsbmp]_
    image/png       Optional   Portable Network Graphics; see [png]_
    ==============  =========  =====================================

    Image properties such as width, height, depth, and colour type are encoded
    within the image file itself and need not be duplicated here.


Optional properties
~~~~~~~~~~~~~~~~~~~

background
    String indicating the type of background the image targets. This helps the
    boot menu select an appropriate logo variant.

    Valid values are:

    ===============  ===================================================
    Background type  Meaning
    ===============  ===================================================
    light            The image looks best on a white or light background
    dark             The image looks best on a black or dark background
    ===============  ===================================================

.. _os_info:

.. _shared-image-data:

Shared image data
-----------------

When multiple configurations need to load the same binary at different
addresses, the ``image-data`` property allows an image node to share another
node's binary data rather than duplicating it. The referencing node carries
its own ``load``, ``entry`` and other metadata, but obtains the binary
payload from the source node.

Example: two configurations load the same kernel binary at different
addresses without duplicating the data::

    images {
        kernel-1 {
            description = "Linux kernel";
            data = /incbin/("Image");
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "none";
            load = <0x40200000>;
            entry = <0x40200000>;
            hash-1 {
                algo = "sha256";
            };
        };
        kernel-board-b {
            description = "Linux kernel at alternate address";
            image-data = "kernel-1";
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "none";
            load = <0x80200000>;
            entry = <0x80200000>;
            hash-1 {
                algo = "sha256";
            };
        };
    };
    configurations {
        default = "conf-board-a";
        conf-board-a {
            kernel = "kernel-1";
            fdt = "fdt-board-a";
        };
        conf-board-b {
            kernel = "kernel-board-b";
            fdt = "fdt-board-b";
        };
    };

Both ``kernel-1`` and ``kernel-board-b`` are full image nodes. The FIT
producer (e.g. mkimage) resolves the ``image-data`` reference so that
both nodes point to the same binary payload. In external-data mode both
nodes reference the same data region, avoiding duplication. In inline
mode the producer copies the data into both nodes. Each node has its own
hash, which covers the same bytes. Because the referencing node is a
normal image node it is included in the configuration signature with no
special handling.

The ``image-data`` property is retained in the resolved FIT alongside
the produced ``data``, ``data-offset`` or ``data-size`` properties. This
lets a producer that later re-processes the FIT (e.g. to convert between
inline and external-data mode) recognise the sharing relationship without
having to compare byte content. If ``image-data`` and the data
properties disagree the FIT is malformed and the producer must reject
it.

Chained references are not permitted: the target of ``image-data`` must
not itself carry an ``image-data`` property.

No properties are inherited from the source node; all metadata must be
set explicitly. Only the binary payload is shared.

FIT consumers (e.g. bootloaders) shall ignore the ``image-data``
property. The ``data``, ``data-offset`` and ``data-size`` properties are
authoritative.

Sharing encrypted image data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

When the source node is encrypted (carries a ``cipher`` sub-node, see
`Cipher nodes`_), the bytes stored on disk (and therefore the bytes shared
through ``image-data``) are the *ciphertext*. The sharing node must carry
its own ``cipher`` sub-node, because no properties are inherited from the
source. That ``cipher`` sub-node must describe the *same* ciphertext as the
source: the same ``algo``, the same key (``key-name-hint``) and the same IV
(the same ``iv-name-hint``, or the same explicit ``iv``). The
``data-size-unciphered`` of the two nodes must also be equal, since the
plaintext is identical.

This is well-defined because AES-CBC is deterministic: a given plaintext,
key and IV always produce the same ciphertext. Sharing that ciphertext
between two nodes that use identical parameters is simply the same encrypted
payload referenced twice; it is not two encryptions of different data under a
reused IV, so it does not weaken the cipher.

If the two nodes' cipher parameters would produce different ciphertext (for
example a different ``algo``, key or IV, including the independent random IV
that a producer generates when a node provides neither ``iv-name-hint`` nor
``iv``), then the data cannot be shared and the FIT is malformed; the
producer must reject it. To share encrypted data, both nodes must therefore
reference the same IV explicitly, through the same ``iv-name-hint`` or the
same ``iv``.

For example, the encrypted form of the sharing example above keeps a matching
``cipher`` sub-node on both nodes::

    images {
        kernel-1 {
            description = "Linux kernel";
            data = /incbin/("Image");
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "none";
            load = <0x40200000>;
            entry = <0x40200000>;
            cipher {
                algo = "aes256";
                key-name-hint = "kernel-key";
                iv-name-hint = "kernel-iv";
            };
            hash-1 {
                algo = "sha256";
            };
        };
        kernel-board-b {
            description = "Linux kernel at alternate address";
            image-data = "kernel-1";
            type = "kernel";
            arch = "arm64";
            os = "linux";
            compression = "none";
            load = <0x80200000>;
            entry = <0x80200000>;
            cipher {
                algo = "aes256";
                key-name-hint = "kernel-key";
                iv-name-hint = "kernel-iv";
            };
            hash-1 {
                algo = "sha256";
            };
        };
    };

Both ``cipher`` sub-nodes use the same ``algo``, ``key-name-hint`` and
``iv-name-hint``, so the single shared ciphertext decrypts to the same
plaintext for either node. Sharing one IV explicitly, whether through the
same ``iv-name-hint`` as here or through the same ``iv`` value, rather than
relying on a producer-generated random IV, is what makes the shared
ciphertext well-defined.

The example's data is still plaintext, so it does not include
``data-size-unciphered``: the producer adds it to both image nodes when it
encrypts the data.

OS Information node
-------------------

The 'os-info' node provides information about an image, specifically targeting
images which constitute an operating system. The properties are based on a
subset of the freedesktop.org os-release specification [osrelease]_, limited
to fields useful for display in a boot menu.

The 'os-info' node has the following structure::

    o os-info
        |- name = "OS name"
        |- version = "OS version"
        |- pretty-name = "OS pretty name"
        |- id = "OS identifier"
        |- version-id = "OS version identifier"
        |- home-url = "OS homepage URL"
        |- vendor-name = "OS vendor name"


Mandatory properties
~~~~~~~~~~~~~~~~~~~~

If an 'os-info' node is included, these properties are mandatory:

name
    A string identifying the operating system, without a version component,
    and suitable for presentation to the user.

    Examples::

        name = "Fedora Linux";

        name = "Ubuntu";

version
    A string identifying the operating system version, excluding any OS name
    information, possibly including a release code name, and suitable for
    presentation to the user.

    Examples::

        version = "32 (Workstation Edition)";

        version = "20.04.1 LTS (Focal Fossa)";


Optional properties
~~~~~~~~~~~~~~~~~~~

id
    A lower-case string identifying the operating system, excluding version
    information and without spaces or other characters outside of 0-9, a-z,
    ".", "_" and "-".

    Examples::

        id = "fedora";

        id = "debian";

id-like
    A list of operating system identifiers in the same syntax as id. This should
    list identifiers of operating systems that are closely related to the local
    operating system in regards to packaging and programming interfaces.

    Examples::

        id-like = "rhel", "centos", "fedora";

        id-like = "debian";

image-id
    A lower-case string identifying a specific image of the operating system.

    Examples::

        image-id = "vendorx-cashier-system";

        image-id = "netbook-image";

image-version
    A lower-case string identifying the OS image version.

    Examples::

        image-version = "33";

        image-version = "47.1rc1";

pretty-name
    A pretty operating system name in a format suitable for presentation to
    the user. May or may not contain a release code name or OS version of
    some kind.

    Examples::

        pretty-name = "Fedora Linux 32 (Workstation Edition)";

        pretty-name = "Ubuntu 20.04.1 LTS";

home-url
    Link to the homepage for the operating system. This may be displayed as
    a QR code or stored for informational purposes.

    Example::

        home-url = "https://fedoraproject.org/";

os-variant
    A string identifying a specific variant or edition of the operating
    system suitable for presentation to the user.

    Examples::

        os-variant = "Workstation Edition";

        os-variant = "Server Edition";

variant-id
    A lower-case string identifying a specific variant or edition of the
    operating system.

    Examples::

        variant-id = "workstation";

        variant-id = "server";

vendor-name
    The name of the operating system vendor.

    Examples::

        vendor-name = "Fedora Project";

        vendor-name = "Canonical Ltd.";

vendor-url
    Link to the vendor homepage. This may be displayed as a QR code or stored
    for informational purposes.

    Examples::

        vendor-url = "https://fedoraproject.org/";

        vendor-url = "https://canonical.com/";

version-codename
    A lower-case string identifying the operating system release code name,
    excluding any OS name information or release version, and suitable for
    processing by scripts or usage in generated filenames.

    Examples::

        version-codename = "focal";

        version-codename = "jammy";

version-id
    A lower-case string identifying the operating system release, excluding
    any OS name information or release code name, and suitable for processing
    by scripts or usage in generated filenames.

    Examples::

        version-id = "32";

        version-id = "20.04";


.. index:: OS-request nodes

.. _os-request-nodes:

OS-request nodes
----------------

An OS can ask the bootloader for information it needs early in boot,
such as random data to seed its random-number generator,
by adding OS-request nodes to its image node.
OS requests come from Verified Boot for Embedded [VBE]_,
hence the ``vbe,`` prefix on their compatible strings and properties.

::

    o aslr-rand
        |- compatible = "vbe,aslr-rand"
        |- vbe,size = <8>
        |- vbe,required

The node name should be descriptive but is not otherwise specified.
It must not start with ``hash`` or ``signature``,
nor be ``cipher``, ``dm-verity``, ``logo`` or ``os-info``,
since tools such as U-Boot use those names to identify other image sub-nodes.
It must not have a unit address,
since libfdt matches a name such as ``cipher@0`` as ``cipher``.
The bootloader identifies each request by its compatible string,
and ignores sub-nodes which do not have one starting with ``vbe,``.

The bootloader passes what was requested to the OS in the ``/chosen`` node of
the devicetree,
using the standard property for each request,
as described by the devicetree schema [dtschema]_
and listed in :numref:`table_os_requests`.
The OS then needs no knowledge of OS requests to use the result,
and a bootloader which does not implement OS requests can still provide the
same properties by other means.

OS requests therefore only apply when the bootloader passes a devicetree to the
OS.
On a boot path which cannot deliver the ``/chosen`` properties,
every request is unsatisfiable (see `Handling requests`_).
When the bootloader starts the OS as a UEFI application [UEFI]_
and provides the ``EFI_RNG_PROTOCOL``,
the OS can obtain random data through that protocol instead,
so the bootloader may ignore optional requests for random data.
This does not apply to a request with ``vbe,required``.

Mandatory properties
~~~~~~~~~~~~~~~~~~~~

compatible
    The request, as a single string ``"vbe,<request>"``.
    See :numref:`table_os_requests` for the defined requests.

Conditionally mandatory properties
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

vbe,size
    The number of bytes of data requested, as a 32-bit value.
    :numref:`table_os_requests` says whether each request needs this property
    and which sizes are valid.

Optional properties
~~~~~~~~~~~~~~~~~~~

vbe,required
    Boolean.
    The OS cannot run correctly without this request.
    See `Handling requests`_.

Defined requests
~~~~~~~~~~~~~~~~

.. tabularcolumns:: | l l J |
.. _table_os_requests:
.. table:: OS requests

   =================== ============== ==========================================
   Compatible          vbe,size       Provided in /chosen
   =================== ============== ==========================================
   vbe,aslr-rand       Optional,      ``kaslr-seed``: 64 bits of random data,
                       default 8;     which the OS uses to randomise its
                       if present,    address-space layout
                       must be 8
   vbe,random-seed     Mandatory,     ``rng-seed``: at least ``vbe,size`` bytes
                       at least 1     of random data, which the OS uses to seed
                                      its random-number generator
   =================== ============== ==========================================

The bootloader must take the random data for both requests from a source
which the platform considers cryptographically secure,
providing fresh, unpredictable data,
such as a hardware random-number generator or a properly seeded deterministic
random-bit generator (DRBG).
If it has no such source, the request is unsatisfiable.
The OS may treat ``rng-seed`` as having full entropy.
The bootloader must not use the same data for ``kaslr-seed`` and ``rng-seed``,
e.g. it can read the random source separately for each.

A ``kaslr-seed`` or ``rng-seed`` value already present in the devicetree
passed with the OS is not fresh, so the bootloader replaces it,
whatever its size.
If the bootloader skips the request (see `Handling requests`_),
it should still remove that value.
For ``vbe,random-seed``, ``vbe,size`` is a minimum:
the bootloader may provide a longer seed,
and must not provide a shorter one than it would without the request.

Handling requests
~~~~~~~~~~~~~~~~~

A bootloader which does not implement OS requests ignores the request nodes
and boots the OS as usual,
so ``vbe,required`` only has an effect with a bootloader which implements them.

Such a bootloader may be unable to handle a request because:

- it does not implement that particular request (it is *unsupported*),
- it implements the request but cannot provide it, e.g. there is no suitable
  random source, the size is larger than it can provide, or no devicetree is
  passed to the OS (it is *unsatisfiable*), or
- the request does not follow this specification, e.g. a mandatory
  ``vbe,size`` is missing, is not a 32-bit value, or has a value which is
  not valid for the request
  (it is *malformed*).

If such a request has ``vbe,required``, the bootloader must not boot the OS.
Otherwise it skips the request, should report it, and boots the OS anyway.

An image must hold at most one request with each compatible string,
treating ``vbe,random-rand`` as ``vbe,random-seed``.
If it holds more than one, the request is malformed,
and it is required if any of them has ``vbe,required``.

Signing
~~~~~~~

OS-request nodes are included in a configuration signature
(see :ref:`hash_contents`),
so a signed FIT protects their properties,
including ``vbe,required``.
A FIT with OS-request nodes verifies only with a bootloader which builds the
node list in the same way as the tool which signed it,
so the two must be updated together.
A FIT signed by a tool which does not include them fails to verify with a
bootloader which does,
so it must be signed again, and the reverse also fails.
A verifier must not fall back to the earlier node list,
since the request nodes would then not be protected.
FITs without OS-request nodes are not affected.

Compatibility
~~~~~~~~~~~~~

This section revises the earlier OS-request definitions referenced from
[VBE]_.
Those return the data in a ``data`` property of a copy of each request node
under ``/chosen``, rather than in the standard properties,
and default ``vbe,aslr-rand`` to 4 bytes.
Mainline U-Boot, from v2023.01 to at least v2027.01-rc1,
accepts only ``vbe,random-rand`` in place of ``vbe,random-seed``,
so where it processes OS requests,
a required ``vbe,random-seed`` stops the boot and an optional one is skipped.
A bootloader may accept ``vbe,random-rand`` as another name for
``vbe,random-seed``.

'/configurations' node
----------------------

The 'configurations' node creates convenient, labeled
:index:`boot configurations <pair: boot; configurations>`,
which combine together :index:`kernel images <pair: kernel; image>` with their
:index:`ramdisks` and fdt blobs.

The 'configurations' node has the following structure::

    o configurations
        |- default = "default configuration sub-node unit name"
        |
        o config-1 {...}
        o config-2 {...}
        ...


Optional property
~~~~~~~~~~~~~~~~~

default
    Selects one of the configuration sub-nodes as a default configuration.

Mandatory nodes
~~~~~~~~~~~~~~~

configuration-sub-node-unit-name
    At least one configuration sub-node is required.

Optional nodes
~~~~~~~~~~~~~~

signature-1
    Each signature sub-node represents a separate signature
    calculated for the configuration according to specified algorithm.


Configuration nodes
-------------------

Each configuration has the following structure::

    o config-1
        |- description = "configuration description";
        |- kernel = "kernel sub-node unit name";
        |- cmdline = "command line for next boot stage";
        |- fdt = "fdt sub-node unit-name" [, "fdt overlay sub-node unit-name", ...];
        |- ramdisk = "ramdisk sub-node unit-name";
        |- loadables = "loadables sub-node unit-name" [, ...];
        |- script = "script sub-node unit-name";
        |- compatible = "vendor,board-style device tree compatible string";
        |- logos = "log sub-node unit-name" [, ...];
        o signature-1 {...}

Mandatory properties
~~~~~~~~~~~~~~~~~~~~

description
    Textual configuration description.

Conditionally mandatory property
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

kernel or firmware
    Unit name of the corresponding :index:`kernel` or :index:`firmware`
    (u-boot, op-tee, etc) image. If both "kernel" and "firmware" are specified,
    control is passed to the firmware image. For `load_only`_ images, these two
    properties are optional.


Optional properties
~~~~~~~~~~~~~~~~~~~

cmdline
    (Only in conjunction with a "kernel" property):
    Command line passed to the next boot stage, e.g. the operating system
    kernel. The value is an UTF-8 encoded string.

fdt
    Unit name of the corresponding fdt blob (component image node of a
    "fdt type"). Additional fdt overlay nodes can be supplied which signify
    that the resulting device tree blob is generated by the first base fdt
    blob with all subsequent overlays applied.

fpga
    Unit name of the corresponding fpga bitstream blob
    (component image node of a "fpga type").

loadables
    Unit name containing a list of additional binaries to be
    loaded at their given locations. "loadables" is a comma-separated list
    of strings. :index:`U-Boot` will load each binary at its given load address
    (see :ref:`prop_load`) and may optionally invoke additional post-processing
    steps on this binary based on its component image node type.

ramdisk
    (Only in conjunction with a "kernel" property):
    Unit name of the corresponding ramdisk to be loaded at the given location.

script
    The image to use when loading a :index:`U-Boot` script (for use with the
    source command).

compatible
    The root compatible string of the bootloader device tree that
    this configuration shall automatically match. If this property is not
    provided, the compatible string will be
    extracted from the fdt blob instead. This is only possible if the fdt is
    not compressed, so images with compressed fdts that want to use compatible
    string matching must always provide this property.

    Note that U-Boot requires the :index:`CONFIG_FIT_BEST_MATCH` option to be
    enabled for this matching to work.

.. _load_only:

load-only
    Indicates that this configuration does not necessarily contain an executable
    image, i.e. kernel or firmware. The configuration's images may be loaded
    into memory for use by the executable image, which comes from another
    configuration or FIT. See see :ref:`multi_step`.

.. _logos_prop:

logos
    Unit names of the corresponding image blobs containing a logo for this
    operating system. Logos are listed in order of preference.

    Multiple logos can be provided to ensure the widest possible bootloader
    support. If any logos are provide, at least one must be in BMP format.
    See :ref:`logos`.

The FDT blob is required to properly boot FDT-based kernel, so the minimal
configuration for 2.6 FDT kernel is (kernel, fdt) pair.

Older, 2.4 kernel and 2.6 non-FDT kernel do not use FDT blob, in such cases
'struct bd_info' must be passed instead of FDT blob, thus fdt property *must
not* be specified in a configuration node.

.. _config_image_refs:

Image references
~~~~~~~~~~~~~~~~

The only non-image properties of a configuration node are ``description``,
``compatible``, ``cmdline`` and ``load-only``.

Every other property is an image reference and shall be a non-empty
stringlist, each string being the unit name of an image node under
'/images'. See :ref:`hash_contents` for how image references are signed.


Configuration-signature nodes
-----------------------------

::

    o signature-1
        |- algo = "algorithm name"
        |- key-name-hint = "key name"
        |- sign-images = "path1", "path2";  /* deprecated */
        |- value = [hash or checksum value]
        |- hashed-strings = <0 len>


Mandatory properties
~~~~~~~~~~~~~~~~~~~~

algo
    See `FIT Algorithm`_.

key-name-hint
    Name of key to use for signing. The keys will normally be in
    a single directory (parameter -k to mkimage). For a given key <name>, its
    private key is stored in <name>.key and the certificate is stored in
    <name>.crt.

The following properties are added as part of signing, and are mandatory:

value
    Actual signature value. This is added by mkimage.

The following properties are added as part of signing, and are optional:

timestamp
    Time when image was signed (standard Unix time_t format)

signer-name
    Name of the signer (e.g. "mkimage")

signer-version
    Version string of the signer (e.g. "2013.01")

comment
    Additional information about the signer or image

padding
    The padding algorithm, it may be pkcs-1.5 or pss,
    if no value is provided we assume pkcs-1.5


.. sectionauthor:: Marian Balakowicz <m8@semihalf.com>
.. sectionauthor:: External data additions, 25/1/16 Simon Glass <sjg@chromium.org>
