# autoconf

[autoconf Home Page](https://www.gnu.org/software/autoconf/)

### Description

> Autoconf is an extensible package of M4 macros that produce shell scripts to automatically configure software source code packages. These scripts can adapt the packages to many kinds of UNIX-like systems without manual user intervention. Autoconf creates a configuration script for a package from a template file that lists the operating system features that the package can use, in the form of M4 macro calls. 

### Build commands

```sh
tar --no-same-owner -xf /src/autoconf-{{ versions.autoconf }}.tar.xz &&
cd                       autoconf-{{ versions.autoconf }}            &&

./configure --prefix=/usr &&

make         &&
make install &&

cd .. &&
rm -rf autoconf-{{ versions.autoconf }}
```
