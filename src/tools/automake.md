# automake

[automake Home Page](https://www.gnu.org/software/automake/)

### Description

> GNU Automake is a tool for automatically generating Makefile.in files compliant with the GNU Coding Standards. Automake requires the use of GNU Autoconf.

### Build commands

```sh
tar --no-same-owner -xf /src/automake-{{ versions.automake }}.tar.xz &&
cd                       automake-{{ versions.automake }}            &&

./configure --prefix=/usr &&

make         &&
make install &&

cd .. &&
rm -rf automake-{{ versions.automake }}
```
