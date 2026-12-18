# Summary

[Preface](./preface.md)

---

# Introduction

- [Objectives](./intro/objectives.md)
- [What is a Linux Distribution?](./intro/distribution.md)
- [The Samadam Project](./intro/samadam.md)
	- [Purpose](./intro/purpose.md)
	- [Core Principles](./intro/principles.md)
	- [Packaging and system configuration](./intro/packaging.md)
	- [Standards](./intro/standards.md)
	- [Free software](./intro/freedom.md)

---

# Bootstrapping the System

- [Preliminaries](./bootstrap/preliminaries.md)
- [System components and book organization](./bootstrap/components.md)
- [The Linux From Scratch Way](./bootstrap/lfs_way.md)
- [The Samadam Way](./bootstrap/samadam_way.md)
	- [General notes on build process](./bootstrap/build.md)
	- [Motivating the initial packages](./bootstrap/packages.md)
	- [Creating the build environment](./bootstrap/environment.md)
- [Bootstrap the root directory layout](./bootstrap/directories.md)
	- [Prerequisites](./bootstrap/prereqs.md)
	- [Create the filesystem package](./bootstrap/filesystem-package.md)
	- [Create the root filesystem](./bootstrap/rootfs.md)

---

# Cross-compiler

- [Acquire sources](./crosscompile/sources.md)
- [Packages list](./crosscompile/packages.md)
	- [Binutils](./crosscompile/binutils.md)
	- [gcc](./crosscompile/gcc.md)
	- [Linux API headers](./crosscompile/linux-headers.md)
	- [glibc](./crosscompile/glibc.md)
	- [libstdc++](./crosscompile/libstdc++.md)

---

# Cross-compiled initial toolchain

- [Introduction](./tools/intro.md)
- [Packages to build on host](./tools/packages.md)
	- [M4](./tools/m4.md)
	- [ncurses](./tools/ncurses.md)
	- [Bash](./tools/bash.md)
	- [coreutils](./tools/coreutils.md)
	- [diffutils](./tools/diffutils.md)
	- [File](./tools/file.md)
	- [Findutils](./tools/findutils.md)
	- [Gawk](./tools/gawk.md)
	- [Grep](./tools/grep.md)
	- [Gzip](./tools/gzip.md)
	- [Make](./tools/make.md)
	- [Patch](./tools/patch.md)
	- [sed](./tools/sed.md)
	- [Tar](./tools/tar.md)
	- [XZ](./tools/xz.md)
    - [zlib](./tools/zlib.md)
	- [Binutils - pass 2](./tools/binutils.md)
	- [gcc - pass 2](./tools/gcc.md)
- [Enter the new rootfs](./tools/rootfs.md)
- [Packages to build in new rootfs](./tools/more-packages.md)
	- [libstdc++](./tools/libstdc++.md)
	- [gettext](./tools/gettext.md)
	- [Bison](./tools/bison.md)
	- [flex](./tools/flex.md)
	- [Perl](./tools/perl.md)
	- [Python](./tools/python.md)
	- [Texinfo](./tools/texinfo.md)
	- [libtool](./tools/libtool.md)
	- [autoconf](./tools/autoconf.md)
	- [automake](./tools/automake.md)
	- [attr](./tools/attr.md)
	- [acl](./tools/acl.md)
	- [libcap](./tools/libcap.md)
	- [util-linux](./tools/util-linux.md)
	- [fakeroot](./tools/fakeroot.md)
- [Clean up and save bootstrap toolchain](./tools/cleanup.md)

---

# Digression on Linux containers

- [Introduction](./containers/intro.md)
- [Sandboxing and isolation](./containers/sandboxing.md)
- [chroot](./containers/chroot.md)
- [BSD Jails](./containers/jails.md)
- [Linux namespaces and cgroups](./containers/namespaces.md)
- [Union filesystems](./containers/union.md)
- [The Open Container Initiative](./containers/oci.md)
- [Run the samadam bootstrap with unshare](./containers/samadam.md)
- [Run the samadam bootstrap as an OCI container](./containers/samadam-oci.md)
- [Difference between a container and a VM](./containers/vms.md)

---

# Creating the samadam base

- [Figuring out what we need](./base/pkg-groups.md)
- [Base package list](./base/list.md)
- [Prototyping a package build system](./base/pkgbuild.md)
	- [Specifying the package build system](./base/spec-pkgbuild.md)
	- [Specifying packages types](./base/pkg-types.md)
	- [Mocking the package build system](./base/mock-pkgbuild.md)
- [Acquire remaining sources](./base/sources.md)
- [Build and install the base packages](./base/install.md)

---

# Creating a live installer image

- [Prerequisites](./installer/prereqs.md)
- [Creating the iso](./installer/iso.md)

---

[Appendix A: Detailed system requirements](./appendices/requirements.md)
[Appendix B: tmpfs](./appendices/tmpfs.md)
[Credits](./credits.md)
[About the Author](./author.md)
