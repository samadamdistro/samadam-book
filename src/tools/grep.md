# Grep

[Grep Home Page](https://www.gnu.org/software/grep/)

### Description

> Grep searches one or more input files for lines containing a match to a specified pattern. By default, Grep outputs the matching lines.

### Build commands

```sh
tar xf $BUILDROOT/src/grep-{{ versions.grep }}.tar.xz &&
cd      grep-{{ versions.grep }}                      &&

./configure --prefix=/usr \
            --host=$TGT &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf grep-{{ versions.grep }}
```
