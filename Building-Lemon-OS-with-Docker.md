# Building Lemon OS

*It is recommended that you [build with docker](https://github.com/fido2020/Lemon-OS/wiki/Building-Lemon-OS-with-Docker), building the toolchain will takes a long time.*

## Prerequisites
_NOTE: Building on WSL2 is doable, however I strongly recommend an actual UNIX system._
* A UNIX-like build system
* Docker
* qemu-nbd

Install the following (Arch) packages:
`qemu`
Or Debian, etc.:
`qemu-utils`

## Cloning
Make sure you use `--recurse-submodules` to get the submodules
`git clone https://github.com/fido2020/Lemon-OS.git --recurse-submodules`

## Configuration
Run ```Scripts/docker-configure.sh``` this will do the following:
* Pull the docker image
* Configure the meson projects
* Build most of the various ports

## Creating/Obtaining disk image
Create a VHD disk image in `Disks/` called `Lemon.vhd` with GPT and a BIOS Boot and Ext2 partition. Then install GRUB or another bootloader with Multiboot support. Or just take the easy route and grab [this blank image w/ bootloader](http://lemonos.org/Disk.vhd.gz)

## Finally build and run
In the main directory run `./docker-make all` to build everything. Finally `./docker-make run` to run Lemon OS with QEMU/KVM for `./docker-make vbox` to run with VirtualBox.