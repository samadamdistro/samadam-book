# Prerequisites

To create the installation media, we first need to compile and install each of the tools utilized by Linux From Scratch in the "temporary toolchain" used to compile the real system, as well as:

- `which` for finding the path to an installed executable program
- `wget` for downloading packages to install
- `kmod` for loading kernel modules needed to use available hardware when installing a new system
- `systemd` as an init system for the installation media, including `systemd-boot` as a bootloader
- `util-linux` for creating the partitions that will be needed
- `dosfsprogs` for creating a VFAT filesystem on the installer ESP
- `e2fsprogs` for creating a root filesystem on the installer
- `lvm2` and `mdadm` in case users want to install onto logical or software raid volumes
- `libaio` and `LZO`, which are dependencies of` lvm2`
- `btrfsprogs` to enable users to create a `btrfs` filesystem on their new installation
- `xfsprogs` to enable user to create an `xfs` filesystem on their new installation
- `iwd` in case users need to connect to a WiFi network during the installation
- `vim` to allow users to edit files during the installation process
- `man-db` and `man-pages` in case users want to read documentation during the installation
- `efivars` to read and manipulate EFI NVMEM variables
- `linux` as a complete kernel is needed to boot into

We also need `libisoburn` on the host system to create the installation media.
