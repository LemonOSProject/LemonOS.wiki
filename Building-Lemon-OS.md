# Building Lemon OS

*It is recommended that you [build with docker](https://github.com/fido2020/Lemon-OS/wiki/Building-Lemon-OS-with-Docker), building the toolchain will takes a long time.*

## Prerequisites
_NOTE: Building on WSL2 is doable, however I strongly recommend an actual UNIX system._
* A UNIX-like build system
* An existing GCC toolchain
* [Meson](https://mesonbuild.com/Getting-meson.html)

As well as the following (Arch) packages:\
`base-devel`, `autoconf`, `python3`, `ninja`, `wget`, `qemu`, `pip`, `nasm`\
Or Debian, etc.:\
`build-essential`, `autoconf`, `python3`, `python3-pip`, `ninja-build`, `qemu-utils`, `nasm`\

## Cloning
Make sure you use `--recurse-submodules` to get the submodules
`git clone https://github.com/fido2020/Lemon-OS.git --recurse-submodules`

## Toolchain
The first step is to build the toolchain.
Open a terminal in the `Toolchain/` directory and run `./buildtoolchain.sh build`. This will build binutils and LLVM for Lemon OS. This will take quite a long time (Can take from 20 minutes to and hour) so you may want to go and do something else. You may run out of RAM whilst building LLVM, so I recommend no more that 5-6 jobs with 8 GB and 10-11 jobs with 16 GB of RAM, this can be changed by setting ```JOBCOUNT``` environment variable/
## Configuration
Go to `Scripts/` and run `./configure.sh` this will configure meson for the Kernel, LibLemon and the Applications. It will then download and build zlib, libpng, freetype and nyancat.

## Creating/Obtaining disk image
Create a VHD disk image in `Disks/` called `Lemon.vhd` with GPT and a BIOS Boot and Ext2 partition. Then install GRUB or another bootloader with Multiboot support. Or just take the easy route and grab [this blank image w/ bootloader](http://api.lemonos.org/Disk.vhd.gz)

## Finally build and run
In the main directory run `make disk` to build the components and a disk image. Finally `make run` to run Lemon OS with QEMU/KVM for `make vbox` to run with VirtualBox.