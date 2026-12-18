# Patch

[Patch Home Page](https://savannah.gnu.org/software/patch/)

### Description

> Patch takes a patch file containing a difference listing produced by the diff program and applies those differences to one or more original files, producing patched versions. 

### Build commands

```sh
tar xf $BUILDROOT/src/patch-{{ versions.patch }}.tar.xz &&
cd      patch-{{ versions.patch }}                      &&

./configure --prefix=/usr   \
            --host=$TGT     \
            --build=$(build-aux/config.guess)

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf patch-{{ versions.patch }}
```
