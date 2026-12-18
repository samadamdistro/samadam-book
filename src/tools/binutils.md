# Binutils - pass 2

The second time around, we compile `Binutils` with the cross-compiler versions of `gcc` and `Binutils` we built in the first pass and install it to true root of what will become our temporary toolchain installation.

```sh
tar xf $BUILDROOT/src/binutils-{{ versions.binutils }}.tar.xz &&
cd      binutils-{{ versions.binutils }}                      &&

mkdir build &&
cd    build &&

../configure                   \
    --prefix=/usr              \
    --build=$(../config.guess) \
    --host=$TGT                \
    --disable-nls              \
    --enable-shared            \
    --enable-gprofng=no        \
    --disable-werror &&

make                               &&
make DESTDIR=$SAROOTFS install -j1 &&

install -vm755 libctf/.libs/libctf.so.0.0.0 $SAROOTFS/usr/lib &&

cd ../.. &&
rm -rf binutils-{{ versions.binutils }}
```
