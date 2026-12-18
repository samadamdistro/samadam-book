# XZ

[XZ Home Page](https://tukaani.org/xz/)

### Description

> XZ Utils is free general-purpose data compression software with a high compression ratio. XZ Utils were written for POSIX-like systems, but also work on some not-so-POSIX systems. XZ Utils are the successor to LZMA Utils. 

### Build commands

```sh
tar xf $BUILDROOT/src/xz-{{ versions.xz }}.tar.xz &&
cd      xz-{{ versions.xz }}                      &&

./configure --prefix=/usr                     \
            --host=$TGT                       \
            --build=$(build-aux/config.guess) \
            --disable-static &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf xz-{{ versions.xz }}
```

### Notes

We deviate from the Linux From Scratch convention of installing documentation into versioned directories, which is generally not followed by other distributions, which tend to stick with the package default settings.
