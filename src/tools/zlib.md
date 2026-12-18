# zlib

[zlib Home Page](https://www.zlib.net/)

### Description

> zlib is designed to be a free, general-purpose, legally unencumbered -- that is, not covered by any patents -- lossless data-compression library for use on virtually any computer hardware and operating system.

### Build commands

```sh
tar xf $BUILDROOT/src/zlib-{{ versions.zlib }}.tar.gz &&
cd      zlib-{{ versions.zlib }}            &&

./configure --prefix=/usr &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf zlib-{{ versions.zlib }}
```
