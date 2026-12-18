# Diffutils

[Diffutils Home Page](https://www.gnu.org/software/diffutils/)

### Description

> GNU Diffutils is a package of several programs related to finding differences between files.

### Build commands

```sh
tar xf $BUILDROOT/src/diffutils-{{ versions.diffutils }}.tar.xz &&
cd      diffutils-{{ versions.diffutils }}                      &&

./configure --prefix=/usr \
            --host=$TGT &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf diffutils-{{ versions.diffutils }}
```
