# Python

[Python Home Page](https://www.python.org)

### Description

> Python is a programming language that lets you work quickly and integrate systems more effectively.

### Build commands

```sh
tar --no-same-owner -xf /src/Python-{{ versions.python }}.tar.xz &&
cd                       Python-{{ versions.python }}            &&

./configure --prefix=/usr   \
            --enable-shared \
            --without-ensurepip &&

make         &&
make install &&

cd .. &&
rm -rf Python-{{ versions.python }}
```
