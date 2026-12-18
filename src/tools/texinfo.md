# Texinfo

[Texinfo Home Page](https://www.gnu.org/software/texinfo/)

### Description

> Texinfo uses a single source file to produce output in a number of formats, both online and printed (DVI, HTML, Info, PDF, XML, etc.). This means that instead of writing different documents for online information and another for a printed manual, you need write only one document.

### Build commands

```sh
tar --no-same-owner -xf /src/texinfo-{{ versions.texinfo }}.tar.xz &&
cd                       texinfo-{{ versions.texinfo }}            &&

./configure --prefix=/usr &&

make         &&
make install &&

cd .. &&
rm -rf texinfo-{{ versions.texinfo }}
```
