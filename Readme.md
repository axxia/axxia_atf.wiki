# ARM Trusted Firmware Build Instructions for AXM56xx

## Setup Build Environment

The cross compilation tools should be in the PATH and CROSS_COMPILE
should contain the proper prefix.

## Build Steps

1 Clone the Axxia ARM Trusted Firmware repository.

    $ git clone https://github.com/lsigithub/arm-trusted-firmware_public.git

2 Checkout the "x9xlf" branch.

    cd arm-trusted-firmware_public
    git checkout x9xlf

3 Build bl31.

    make bl31

4 Create an ELF object of the bl31 binary for inclusion in the SPL.

    ${CROSS_COMPILE}objcopy -I binary -O elf64-littleaarch64 -B aarch64 \
	    --rename-section .data=.monitor build/axxia/release/bl31.bin \
		build/axxia/release/bl31.o
