# sed

[sed Home Page](https://www.gnu.org/software/sed/)

### Description

> sed (stream editor) is a non-interactive command-line text editor. 

### Build commands

```sh
tar xf $BUILDROOT/src/sed-{{ versions.sed }}.tar.xz &&
cd      sed-{{ versions.sed }}                      &&

./configure --prefix=/usr \
            --host=$TGT &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf sed-{{ versions.sed }}
```
