# gcc

[gcc Home Page](https://www.gnu.org/software/gcc/)

### Description

> The GNU Compiler Collection includes front ends for C, C++, Objective-C, Fortran, Ada, Go, and D, as well as libraries for these languages (libstdc++,...). GCC was originally written as the compiler for the GNU operating system. The GNU system was developed to be 100% free software, free in the sense that it respects the user's freedom.

### Build commands

For packaging up `gmp`, `mpfr`, and `mpc` when we create real packages, they will be built separately, but for now, they can simply be extracted into the `gcc` source tree and the `gcc` build will build them as well.

`gcc` also recommends building out-of-tree.

```sh
tar xf $BUILDROOT/src/gcc-{{ versions.gcc }}.tar.xz &&
cd      gcc-{{ versions.gcc }}                      &&

tar xf $BUILDROOT/src/mpfr-{{ versions.mpfr }}.tar.xz &&
mv -v   mpfr-{{ versions.mpfr }} mpfr                 &&
tar xf $BUILDROOT/src/gmp-{{ versions.gmp }}.tar.xz  &&
mv -v   gmp-{{ versions.gmp }} gmp                   &&
tar xf $BUILDROOT/src/mpc-{{ versions.mpc }}.tar.gz  &&
mv -v   mpc-{{ versions.mpc }} mpc                   &&

mkdir build &&
cd    build &&

../configure                                       \
    --target=$TGT                                  \
    --prefix=$SAROOTFS/tools                       \
    --with-sysroot=$SAROOTFS                       \
    --with-newlib                                  \
    --without-headers                              \
    --enable-initfini-array                        \
    --disable-nls                                  \
    --disable-shared                               \
    --disable-multilib                             \
    --disable-decimal-float                        \
    --disable-threads                              \
    --disable-libatomic                            \
    --disable-libgomp                              \
    --disable-libquadmath                          \
    --disable-libssp                               \
    --disable-libvtv                               \
    --disable-libstdcxx                            \
    --enable-languages=c,c++ &&

make         &&
make install &&
 
cd .. &&

cat gcc/limitx.h gcc/glimits.h gcc/limity.h > \
  `dirname $($TGT-gcc -print-libgcc-file-name)`/install-tools/include/limits.h &&

cd .. &&
rm -rf gcc-{{ versions.gcc }}
```

### Notes

Differences from Linux From Scratch include:
- Not changing the default directory name for 64-bit libraries from `lib64` to `lib` - because we made `lib64` a symlink to `lib`, this would make no difference to us.
- Not setting `glibc` minimum compatible version to 2.11 - we are assuming the host system is using an up-to-date `glibc`

Explanations for the non-standard `configure` options we retain from Linux From Scratch:

`--with-newlib`

Since a working C library is not yet available, this ensures that the inhibit_libc constant is defined when building libgcc. This prevents the compiling of any code that requires libc support.

`--without-headers`

When creating a complete cross-compiler, GCC requires standard headers compatible with the target system. For our purposes these headers will not be needed. This switch prevents GCC from looking for them.

`--enable-initfini-array`

This switch forces the use of some internal data structures that are needed but cannot be detected when building a cross compiler.

`--disable-shared`

This switch forces GCC to link its internal libraries statically. We need this because the shared libraries require glibc, which is not yet installed on the target system.

`--disable-multilib`

On x86_64, do not support a multilib configuration. This switch is harmless for x86.

`--disable-decimal-float, --disable-threads, --disable-libatomic, --disable-libgomp, --disable-libquadmath, --disable-libssp, --disable-libvtv, --disable-libstdcxx`

These switches disable support for the decimal floating point extension, threading, libatomic, libgomp, libquadmath, libssp, libvtv, and the C++ standard library respectively. These features will fail to compile when building a cross-compiler and are not necessary for the task of cross-compiling the temporary libc.
