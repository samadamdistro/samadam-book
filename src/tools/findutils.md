# Findutils

[Findutils Home Page](https://www.gnu.org/software/findutils/)

### Description

> The GNU Find Utilities are the basic directory searching utilities of the GNU operating system. These programs are typically used in conjunction with other programs to provide modular and powerful directory search and file locating capabilities to other commands.

### Build commands

```sh
tar xf $BUILDROOT/src/findutils-{{ versions.findutils }}.tar.xz &&
cd      findutils-{{ versions.findutils }}                      &&

./configure --prefix=/usr                   \
            --localstatedir=/var/lib/locate \
            --host=$TGT                     \
            --build=$(build-aux/config.guess) &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf findutils-{{ versions.findutils }}
```
