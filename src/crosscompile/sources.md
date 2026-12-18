# Acquire sources

To download all of the source packages that will be used to create a temporary cross-compiled toolchain:

```sh
cat > $BUILDROOT/src/sources-list << "EOF" &&
https://download.savannah.gnu.org/releases/acl/acl-{{ versions.acl }}.tar.xz
https://download.savannah.gnu.org/releases/attr/attr-{{ versions.attr }}.tar.gz
https://ftpmirror.gnu.org/gnu/autoconf/autoconf-{{ versions.autoconf }}.tar.xz
https://ftpmirror.gnu.org/gnu/automake/automake-{{ versions.automake }}.tar.xz
https://ftpmirror.gnu.org/gnu/bash/bash-{{ versions.bash }}.tar.gz
https://ftpmirror.gnu.org/gnu/binutils/binutils-{{ versions.binutils }}.tar.xz
https://ftpmirror.gnu.org/gnu/bison/bison-{{ versions.bison }}.tar.xz
https://ftpmirror.gnu.org/gnu/coreutils/coreutils-{{ versions.coreutils }}.tar.xz
https://ftpmirror.gnu.org/gnu/diffutils/diffutils-{{ versions.diffutils }}.tar.xz
https://deb.debian.org/debian/pool/main/f/fakeroot/fakeroot_{{ versions.fakeroot }}.orig.tar.gz
https://astron.com/pub/file/file-{{ versions.file }}.tar.gz
https://ftpmirror.gnu.org/gnu/findutils/findutils-{{ versions.findutils }}.tar.xz
https://github.com/westes/flex/releases/download/v{{ versions.flex }}/flex-{{ versions.flex }}.tar.gz
https://ftpmirror.gnu.org/gnu/gawk/gawk-{{ versions.gawk }}.tar.xz
https://ftpmirror.gnu.org/gnu/gcc/gcc-{{ versions.gcc }}/gcc-{{ versions.gcc }}.tar.xz
https://ftpmirror.gnu.org/gnu/gettext/gettext-{{ versions.gettext }}.tar.xz
https://ftpmirror.gnu.org/gnu/glibc/glibc-{{ versions.glibc }}.tar.xz
https://www.linuxfromscratch.org/patches/lfs/development/glibc-{{ versions.glibc }}-fhs-1.patch
https://ftpmirror.gnu.org/gnu/grep/grep-{{ versions.grep }}.tar.xz
https://ftpmirror.gnu.org/gnu/gzip/gzip-{{ versions.gzip }}.tar.xz
https://ftpmirror.gnu.org/gnu/gmp/gmp-{{ versions.gmp }}.tar.xz
https://www.kernel.org/pub/linux/libs/security/linux-privs/libcap2/libcap-{{ versions.libcap }}.tar.xz
https://ftpmirror.gnu.org/gnu/libtool/libtool-{{ versions.libtool }}.tar.xz
https://www.kernel.org/pub/linux/kernel/v6.x/linux-{{ versions.linux }}.tar.xz
https://ftpmirror.gnu.org/gnu/m4/m4-{{ versions.m4 }}.tar.xz
https://ftpmirror.gnu.org/gnu/make/make-{{ versions.make }}.tar.gz
https://ftpmirror.gnu.org/gnu/mpc/mpc-{{ versions.mpc }}.tar.gz
https://ftpmirror.gnu.org/gnu/mpfr/mpfr-{{ versions.mpfr }}.tar.xz
https://ftpmirror.gnu.org/gnu/ncurses/ncurses-{{ versions.ncurses }}.tar.gz
https://ftpmirror.gnu.org/gnu/patch/patch-{{ versions.patch }}.tar.xz
https://www.cpan.org/src/5.0/perl-{{ versions.perl }}.tar.xz
https://www.python.org/ftp/python/{{ versions.python }}/Python-{{ versions.python }}.tar.xz
https://ftpmirror.gnu.org/gnu/sed/sed-{{ versions.sed }}.tar.xz
https://ftpmirror.gnu.org/gnu/tar/tar-{{ versions.tar }}.tar.xz
https://ftpmirror.gnu.org/gnu/texinfo/texinfo-{{ versions.texinfo }}.tar.xz
https://mirrors.edge.kernel.org/pub/linux/utils/util-linux/v{{ versions.util_linux_short }}/util-linux-{{ versions.util_linux }}.tar.xz
https://tukaani.org/xz/xz-{{ versions.xz }}.tar.xz
https://www.zlib.net/zlib-{{ versions.zlib }}.tar.gz
EOF

wget --input-file=$BUILDROOT/src/sources-list -P $BUILDROOT/src
```
