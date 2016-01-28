# Building ARM Trusted Firmware for Axxia

## Overview

Note that only bl31 is used by Axxia.  No other targets are supported.

The cross compilation tools should be in the PATH, CROSS_COMPILE
should contain the proper prefix, and SYSROOT should point to the
target root file system if required by the tools.  ARCH should be set
to arm64.

For example, after installing the Yocto tools, set up the environment
as follows.

```text
$ export PATH=<tool install path>/sysroots/x86_64-pokysdk-linux/usr/bin/aarch64-poky-linux:$PATH
$ export CROSS_COMPILE=aarch64-poky-linux-
$ export SYSROOT=<tool install path>/sysroots/aarch64-poky-linux
$ export ARCH=arm64
```

## Steps

1 Clone the Axxia ARM Trusted Firmware repository.

```text
$ git clone https://github.com/lsigithub/arm-trusted-firmware.git
```

2 Checkout the "axxia-dev" branch.

```text
$ cd arm-trusted-firmware
$ git checkout --track -b axxia-dev
```

3 Build bl31.

```text
$ make PLAT=axxia bl31
```

To add debug output to the console, include DEBUG=1.

```text
$ make DEBUG=1 PLAT=axxia bl31
```

4 Create an ELF object of the bl31 binary for inclusion in the SPL.

```text
$ ${CROSS_COMPILE}objcopy -I binary -O elf64-littleaarch64 -B aarch64 \
    --rename-section .data=.monitor build/axxia/release/bl31.bin \
    build/axxia/release/bl31.o
```

Or, if using DEBUG=1,

```text
$ ${CROSS_COMPILE}objcopy -I binary -O elf64-littleaarch64 -B aarch64 \
    --rename-section .data=.monitor build/axxia/debug/bl31.bin \
    build/axxia/debug/bl31.o
```

Copy bl31.o from above to the spl directory (you may need to create
the spl directory!) in the U-Boot source tree after configuring
U-Boot.
