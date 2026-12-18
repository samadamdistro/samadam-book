# libstdc++

Before getting to the remaining packages, the second pass of `gcc` needs to be completed to include `libstdc++`.

```sh
tar --no-same-owner -xf /src/gcc-{{ versions.gcc }}.tar.xz &&
cd                       gcc-{{ versions.gcc }}            &&

ln -s gthr-posix.h libgcc/gthr-default.h &&

mkdir build &&
cd    build &&

../libstdc++-v3/configure                \
    CXXFLAGS="-g -O2 -D_GNU_SOURCE"      \
    --prefix=/usr                        \
    --disable-multilib                   \
    --disable-nls                        \
    --host=$(uname -m)-samadam-linux-gnu \
    --disable-libstdcxx-pch &&

make         &&
make install &&

cd ../.. &&
rm -rf gcc-{{ versions.gcc }}
```

At this point, complete the installation of isolated system headers:

```sh
/usr/libexec/gcc/x86_64-samadam-linux-gnu/12.2.0/install-tools/mkheaders
```

### Notes

When building in the container, we need to use the `--no-same-owner` flag to `tar` because archive attributes don't play well with the uid mappings and `tar` will otherwise attempt to chown the files to uid 1000, which will not work in the user namespace.
