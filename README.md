# meraki-builder

This repository was created in 2020 when there were no alternative firmwares for
Meraki MS/MX devices.

Since then, LLMs have made creating open drivers for these devices much easier.

Unofficial OpenWrt support is coming for the MS220/MS320 series, and probably
the MX80 if anyone has tokens to throw at the problem.

Other MS devices like the MS420, MS210/225/250, and MS350 do not have secure boot
but are based on Broadcom. An experimental firmware is available upon request,
however again, probably someone with a determined LLM can do a better job.

Newer Meraki devices like the MS120/130/150, MS355/420, and MX series use secure
boot, which makes a custom firmware much harder. Please refer to the issues in this
repository for a background on why those devices remain unsupported.

Please, do not actively develop with the code in this repository, it should be
seen and used for historical reference, not as state-of-the-art. I am not accepting
PRs for improvements on the code in this repo, and have no plans to maintain it
into the future.

----

## MS switches
Scripts and tools to assemble firmware images for the following Meraki switches:
* MS220-8(P)
* MS220-24(P), MS220-48(LP|FP)
* MS22(P) and MS42(P)
* MS320-24(P) and MS320-48(LP|FP)

## MX routers
buildroot support exists for the following MX router models:
* MX80 (`buildroot/board/meraki/mx80`)
* MX84 (`buildroot/board/meraki/mx84`)

# Build instructions

## MS220-series switches

### RedBoot bootloader

Download the binary from [here](https://github.com/halmartin/MS42-GPL-sources-3-18-122/raw/master/redboot/redboot-nocrc-sz.bin) and save to `nor/bin/loader1`

### Kernel

Clone [switch-11-22-ms220](https://github.com/halmartin/switch-11-22-ms220) and follow the instructions in the README to build the kernel

### Rootfs

Download [buildroot](https://www.buildroot.org/download.html) and copy the contents of the `buildroot` directory in this repository over the buildroot source tree

After building the toolchain + target filesystem with `make`, copy `output/images/rootfs.squashfs` to `nor/bin/squashfs`

## MX80 router

### Docker

`cd docker/mx80 && make docker-build`

### Manually

* Download the latest stable release of [buildroot](https://www.buildroot.org/download.html)
* Copy `buildroot/board/meraki/mx80/buildroot-config` to `.config` in your extracted buildroot directory
* Copy `buildroot/board/merkai/mx80` to `board/meraki/mx80` in your buildroot tree
* Run `make` to build buildroot, the bootable/flashable image can be found in `output/images/ubi_image.bin`
