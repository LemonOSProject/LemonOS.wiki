# Building Lemon OS with Docker

## Prerequisites
* A UNIX-like build system
* Docker
* qemu-nbd

Install the following (Arch) packages:
`git`, `docker`, `qemu` \
Or Debian, Ubuntu, etc.:
`git`, `docker.io`, `qemu-utils` \

## Cloning
Make sure you use `--recurse-submodules` to get the submodules
`git clone https://github.com/fido2020/Lemon-OS.git --recurse-submodules`

## Configuration
Run ```Scripts/docker-configure.sh``` this will do the following:
* Pull the docker image
* Configure the meson projects
* Build most of the various ports

## Creating/Obtaining disk image
Install the GRUB package for your distro and run `Scripts/createdisk.sh` or just take the easy route and grab [this blank image w/ bootloader](http://api.lemonos.org/Disk.vhd.gz)

## Finally build and run
In the main directory run `./docker-make all` to build everything. Finally `./docker-make run` to run Lemon OS with QEMU/KVM for `./docker-make vbox` to run with VirtualBox.