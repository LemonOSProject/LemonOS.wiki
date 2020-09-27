# Building Lemon OS

## Prerequisites
_NOTE: Windows Subsystem for Linux may work but it will be a pain without WSL 2 as you need to be able to mount Ext2 partitions._
* A UNIX-like build system
* An existing GCC toolchain
* [Meson](https://mesonbuild.com/Getting-meson.html)

As well as the following (Arch) packages:
`base-devel`, `autoconf`, `gmp`, `libmpc`, `mpfr`, `python3`, `ninja`, `wget`, `qemu`, `pip`, `nasm`
Or Debian, etc.:
`build-essential`, `autoconf`, `bison`, `flex`, `libgmp3-dev`, `libmpc-dev`, `libmpfr-dev`, `texinfo`, `python3`, `python3-pip`, `ninja-build`, `qemu-utils`, `nasm`

## Cloning
Make sure you use `--recurse-submodules` to get the submodules
`git clone https://github.com/fido2020/Lemon-OS.git --recurse-submodules`

## Toolchain
The first step is to build the toolchain.
Open a terminal in the `Toolchain/` directory and run `./buildtoolchain.sh build`. This will build binutils and GCC for Lemon OS. This will take quite a long time (Could take 10 minutes with ~6 cores, or over 30 minutes to an hour on a less powerful computer) so you may want to go and do something else.

GCC and binutils have now been built, but libstdc++ cannot be built yet as it wants the C Library.

## C Library and libstdc++
To build mlibc goto `Scripts/` and run `./libc.sh`. This will build mlibc. Now head back over to `Toolchain/` and run `./buildtoolchain.sh libstdcpp`.

## Configuration
Go to `Scripts/` and run `./configure.sh` this will configure meson for the Kernel, LibLemon and the Applications. It will then download and build zlib, libpng, freetype and nyancat.

## Creating/Obtaining disk image
Create a VHD disk image in `Disks/` called `Lemon.vhd` with GPT and a BIOS Boot and Ext2 partition. Then install GRUB or another bootloader with Multiboot support. Or just take the easy route and grab [this image](http://lemonos.org/Disk.vhd.gz)

## Finally build and run
In the main directory run `make disk` to build the components and a disk image. Finally `make run` to run Lemon OS with QEMU/KVM for `make vbox` to run with VirtualBox.