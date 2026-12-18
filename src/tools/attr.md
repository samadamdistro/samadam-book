# attr

[attr Home Page](https://savannah.nongnu.org/projects/attr)

### Description

> Commands for manipulating filesystem extended attributes.

### Build commands

```sh
tar --no-same-owner -xf /src/attr-{{ versions.attr }}.tar.gz &&
cd                       attr-{{ versions.attr }}            &&

./configure --prefix=/usr     \
            --disable-static  \
            --sysconfdir=/etc &&

make         &&
make install &&

cd .. &&
rm -rf attr-{{ versions.attr }}
```
