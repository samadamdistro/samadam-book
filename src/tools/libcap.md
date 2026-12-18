# libcap

[libcap Home Page](https://sites.google.com/site/fullycapable/)

### Description

> An alternative to the superuser model of privilege under Linux.

### Build commands

```sh
tar --no-same-owner -xf /src/libcap-{{ versions.libcap }}.tar.xz &&
cd                       libcap-{{ versions.libcap }}            &&

sed -i '/install -m.*STA/d' libcap/Makefile &&

make prefix=/usr lib=lib         &&
make prefix=/usr lib=lib install &&

chmod -v 755 /usr/lib/lib{cap,psx}.so.{{ versions.libcap }} &&

cd .. &&
rm -rf libcap-{{ versions.libcap }}
```
