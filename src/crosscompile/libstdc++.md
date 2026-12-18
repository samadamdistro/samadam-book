# libstdc++

Finally, we need to build `libstdc++`, which we initially excluded from the `gcc` build because it depends upon `glibc`, which was not yet available.

```sh
tar xf $BUILDROOT/src/gcc-{{ versions.gcc }}.tar.xz &&
cd      gcc-{{ versions.gcc }}                      &&

mkdir build &&
cd    build &&

../libstdc++-v3/configure           \
    --host=$TGT                     \
    --build=$(../config.guess)      \
    --prefix=/usr                   \
    --disable-multilib              \
    --disable-nls                   \
    --disable-libstdcxx-pch         \
    --with-gxx-include-dir=/tools/$TGT/include/c++/{{ versions.gcc }} &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd ../.. &&
rm -rf gcc-{{ versions.gcc }}
```
