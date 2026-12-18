# The Linux From Scratch Way

In Linux From Scratch, the process of bootstrapping a new `lfs` system from a pre-existing Linux build host consists of first building, on the host system:
- `binutils`
- `gcc` (C and C++ only)
- `Linux API headers`
- `glibc`
- `libstdc++`

This initial set of tooling is then used to cross-compile a minimal set of temporary tools for building a complete system, consisting of:
- `m4`
- `ncurses`
- `bash`
- `coreutils`
- `diffutils`
- `file`
- `findutils`
- `gawk`
- `grep`
- `gzip`
- `make`
- `patch`
- `sed`
- `tar`
- `xz`

`binutils` and `gcc` are then rebuilt using the cross-compiled toolchain. Finally, additional tooling is built inside of a chroot. This includes:
- `gettext`
- `bison`
- `Perl`
- `Python`
- `texinfo`
- `util-linux`

This is all done on a dedicated partition or partitions, separate from the host's root filesystem, within a minimal directory layout that is a subset of the Filesystem Hierarchy Standard needed in order to have a place to put the newly built temporary tools.

The complete Linux From Scratch system is then built and installed, in-place, using these temporary tools inside of this same chroot.
