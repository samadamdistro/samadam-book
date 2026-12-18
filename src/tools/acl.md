# acl

[acl Home Page](https://savannah.nongnu.org/projects/acl)

### Description

> Commands for manipulating POSIX access control lists.

### Build commands

```sh
tar --no-same-owner -xf /src/acl-{{ versions.acl }}.tar.xz &&
cd                       acl-{{ versions.acl }}            &&

./configure --prefix=/usr    \
            --disable-static &&

make         &&
make install &&

cd .. &&
rm -rf acl-{{ versions.acl }}
```
