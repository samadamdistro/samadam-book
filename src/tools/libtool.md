# libtool

[libtool Home Page](https://www.gnu.org/software/libtool/)

### Description

> GNU Libtool is a generic library support script that hides the complexity of using shared libraries behind a consistent, portable interface. 

### Build commands

```sh
tar --no-same-owner -xf /src/libtool-{{ versions.libtool }}.tar.xz &&
cd                       libtool-{{ versions.libtool }}            &&

./configure --prefix=/usr &&

make         &&
make install &&

rm -fv /usr/lib/libltdl.a &&

cd .. &&
rm -rf libtool-{{ versions.libtool }}
```
