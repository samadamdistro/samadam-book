# Figuring out what we need

## Creating a usable system

What constitutes a minimally sufficient base system for a Linux distribution? The most minimal GNU system that is likely in widespread non-container, non-embedded use is the Arch Linux `base` package group, which consists of:
- `bash`
- `bzip2`
- `coreutils`
- `file`
- `filesystem`
- `findutils`
- `gawk`
- `gcc-libs`
- `gettext`
- `glibc`
- `grep`
- `gzip`
- `iproute2`
- `iputils`
- `licenses`
- `pacman`
- `pciutils`
- `procps-ng`
- `psmisc`
- `sed`
- `shadow`
- `systemd`
- `systemd-sysvcompat`
- `tar`
- `util-linux`
- `xz`

You of course need to add `linux` itself and a bootloader to make the system bootable, and the Arch installation guide recommends installing `linux-firmware` and microcode for your processor. Whether or not you require firmware depends upon the devices your system has, and you certainly don't need *all* the firmware, but Arch errs on the side of caution and the default package installs all of it. Of course, some systems, in particular container images, don't need to be bootable, and don't require `linux`, a bootloader, or any firmware.

## What is truly minimal?

It is certainly possible to go smaller. Alpine Linux includes only `musl` and `BusyBox`, plus the kernel and bootloader if not a container image. A popular container image on Docker hub is the `busybox` image, which contains *only* `BusyBox`, which is still roughly the same size but statically links `BusyBox` with either `musl` or `uclibc` so that the entire image is just a single file.

Google's distroless project attempts to take container images and rip out all of the nonessential components, leaving behind only the application, whatever libraries it needs, and the files it actually uses. One reason for the design of the Go programming language, and part of how it became popular for microservices application architectures, is that it only supports static linking, and it doesn't use a system's C library at all by default, instead directly implementing its own version, which works well on Linux because Linux guarantees a stable ABI. This means, like the `busybox` container image, you can make a single application version of Linux that consists of only one file (if in a container), or one file plus the other files needed by the kernel and bootloader. This is as close as you can get to a unikernel without actually creating a unikernel.

## Packages needed for building

The `base` package group for Arch Linux includes quite a bit less than Linux From Scratch. The reason for this is Linux From Scratch requires that you build all packages in-place, which means you need the build tools to do this. Arch Linux includes these in a separate package called `base-devel`, which includes:
- `autoconf`
- `automake`
- `binutils`
- `bison`
- `fakeroot`
- `file`
- `findutils`
- `flex`
- `gawk`
- `gcc`
- `gettext`
- `grep`
- `groff`
- `gzip`
- `libtool`
- `m4`
- `make`
- `pacman`
- `patch`
- `pkgconf`
- `sed`
- `sudo`
- `texinfo`
- `which`

This is much closer to Linux From Scratch, replacing `pkg-config` with the similar `pkgconf` and installing `groff` as a standalone package, not including `man-db` or `man-pages`, not including a text editor (not because one isn't needed, but because Arch believes in letting you choose for yourself which editor you want).

Note that Arch may at first appear to include even less, but mostly this is because they are hidden as dependencies of `pacman`, which requires `gpgme`, `curl`, and `libarchive`, which in turn end up pulling in most of what Linux From Scratch includes. The exceptions are the tools Linux From Scratch pulls in to allow you to run the test suites. These are critical for the packagers themselves, but not necessarily for users, and allows you to exclude things like `DejaGNU`, `TCL`, and `Perl`. Arch also does not include `meson` and `ninja`, which in turn require `Python` and are required to build `systemd`, and later `GNOME` if you choose to include that as a desktop environment.

## What is needed for an installer?

This is a separate question from what is needed for a basic system, because an installer needs to take a more kitchen-sink approach. To be usable as a standalone tool, an installer needs to recognize all possible hardware, needs to recognize software raid and logical volumes, needs to have the ability to connect to both wired and wireless networks, needs to have the ability to partition and format disks and filesystems, and it needs to include documentation and some way to browse the documentation. In line with these requirements, the `archiso` Arch live installer image includes the following packages (*in addition to* `base`):
- `alsa-utils`
- `amd-ucode`
- `arch-install-scripts`
- `archinstall`
- `b43-fwcutter`
- `bind-tools`
- `brltty`
- `broadcom-wl`
- `btrfs-progs`
- `clonezilla`
- `cloud-init`
- `crda`
- `cryptsetup`
- `darkhttpd`
- `ddrescue`
- `dhclient`
- `dhcpcd`
- `diffutils`
- `dmraid`
- `dnsmasq`
- `dosfstools`
- `e2fsprogs`
- `edk2-shell`
- `efibootmgr`
- `espeakup`
- `ethtool`
- `exfatprogs`
- `f2fs-tools`
- `fatresize`
- `fsarchiver`
- `gnu-netcat`
- `gpart`
- `gpm`
- `gptfdisk`
- `grml-zsh-config`
- `hdparm`
- `intel-ucode`
- `ipw2100-fw`
- `ipw2200-fw`
- `irssi`
- `iw`
- `iwd`
- `jfsutils`
- `kitty-terminfo`
- `less`
- `lftp`
- `libfido2`
- `libusb-compat`
- `linux`
- `linux-atm`
- `linux-firmware`
- `livecd-sounds`
- `lsscsi`
- `lvm2`
- `lynx`
- `man-db`
- `man-pages`
- `mc`
- `mdadm`
- `memtest86+`
- `mkinitcpio`
- `mkinitcpio-archiso`
- `mkinitcpio-nfs-utils`
- `modemmanager`
- `mtools`
- `nano`
- `nbd`
- `ndisc6`
- `nfs-utils`
- `nilfs-utils`
- `nmap`
- `ntfs-3g`
- `nvme-cli`
- `openconnect`
- `openssh`
- `openvpn`
- `partclone`
- `parted`
- `partimage`
- `pcsclite`
- `ppp`
- `pptpclient`
- `pv`
- `qemu-guest-agent`
- `reflector`
- `reiserfsprogs`
- `rp-pppoe`
- `rsync`
- `rxvt-unicode-terminfo`
- `screen`
- `sdparm`
- `sg3_utils`
- `smartmontools`
- `sof-firmware`
- `squashfs-tools`
- `sudo`
- `syslinux`
- `systemd-resolvconf`
- `tcpdump`
- `terminus-font`
- `termite-terminfo`
- `testdisk`
- `tmux`
- `tpm2-tss`
- `udftools`
- `usb_modeswitch`
- `usbmuxd`
- `usbutils`
- `vim`
- `virtualbox-guest-utils-nox`
- `vpnc`
- `wireless-regdb`
- `wireless_tools`
- `wpa_supplicant`
- `wvdial`
- `xfsprogs`
- `xl2tpd`
- `zsh`

## Strategies for creating package groups

Mixing the approaches here suggests four initial groupings to create:
- `base`: essential packages to create a usable, interactive system
- `minimal`: minimal packages needed to run as a container
- `base-build`: packages needed to build `base`
- `base-test`: packages needed to run the test suites for `base`

Addtionally, we will need to create all of the packages needed for a live installer. For simplicity, we will not initially include the VM guest utilities or support MBR bootloading.
