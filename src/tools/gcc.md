# gcc - pass 2

Now we also compile `gcc` using the cross-compiler versions of `gcc` and `Binutils`.

```sh
tar xf $BUILDROOT/src/gcc-{{ versions.gcc }}.tar.xz &&
cd      gcc-{{ versions.gcc }}                      &&

tar xf $BUILDROOT/src/mpfr-{{ versions.mpfr }}.tar.xz &&
mv -v   mpfr-{{ versions.mpfr }} mpfr                 &&
tar xf $BUILDROOT/src/gmp-{{ versions.gmp  }}.tar.xz  &&
mv -v   gmp-{{ versions.gmp  }} gmp                   &&
tar xf $BUILDROOT/src/mpc-{{ versions.mpc  }}.tar.gz  &&
mv -v   mpc-{{ versions.mpc  }} mpc                   &&

mkdir build &&
cd    build &&

mkdir -pv $TGT/libgcc                                         &&
ln -s ../../../libgcc/gthr-posix.h $TGT/libgcc/gthr-default.h &&

../configure                                       \
    --build=$(../config.guess)                     \
    --host=$TGT                                    \
    --prefix=/usr                                  \
    CC_FOR_TARGET=$TGT-gcc                         \
    --with-build-sysroot=$SAROOTFS                 \
    --enable-initfini-array                        \
    --enable-languages=c,c++                       \
    --disable-nls                                  \
    --disable-multilib                             \
    --disable-decimal-float                        \
    --disable-libatomic                            \
    --disable-libgomp                              \
    --disable-libquadmath                          \
    --disable-libssp                               \
    --disable-libvtv                               \
    --disable-libstdcxx &&

make                           &&
make DESTDIR=$SAROOTFS install &&

ln -fsv gcc $SAROOTFS/usr/bin/cc &&

cd ../.. &&
rm -rf gcc-{{ versions.gcc }}
```
