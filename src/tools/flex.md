# flex

[flex Home Page](https://github.com/westes/flex)

### Description

> This is flex, the fast lexical analyzer generator.
>
> flex is a tool for generating scanners: programs which recognize lexical patterns in text.

### Build commands

```sh
tar --no-same-owner -xf /src/flex-{{ versions.flex }}.tar.gz &&
cd                       flex-{{ versions.flex }}            &&

./configure --prefix=/usr    \
            --disable-static &&

make         &&
make install &&

cd .. &&
rm -rf flex-{{ versions.flex }} &&

ln -sv flex /usr/bin/lex
```
