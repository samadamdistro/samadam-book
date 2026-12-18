# Make

[Make Home Page](https://www.gnu.org/software/make/)

### Description

> GNU Make is a tool which controls the generation of executables and other non-source files of a program from the program's source files.
>
> Make gets its knowledge of how to build your program from a file called the makefile, which lists each of the non-source files and how to compute it from other files. When you write a program, you should write a makefile for it, so that it is possible to use Make to build and install the program.

### Build commands

```sh
tar xf $BUILDROOT/src/make-{{ versions.make }}.tar.gz &&
cd      make-{{ versions.make }}                      &&

./configure --prefix=/usr   \
            --without-guile \
            --host=$TGT     \
            --build=$(build-aux/config.guess)

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf make-{{ versions.make }}
```
