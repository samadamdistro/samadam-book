# ncurses

[ncurses Home Page](https://invisible-island.net/ncurses/announce.html)

### Description

> The ncurses (new curses) library is a free software emulation of curses in System V Release 4.0 (SVr4), and more. It uses terminfo format, supports pads and color and multiple highlights and forms characters and function-key mapping, and has all the other SVr4-curses enhancements over BSD curses. SVr4 curses became the basis of X/Open Curses.

### Build commands

```sh
tar xf $BUILDROOT/src/ncurses-{{ versions.ncurses }}.tar.gz &&
cd      ncurses-{{ versions.ncurses }}                      &&

sed -i s/mawk// configure &&

mkdir build &&
pushd build &&

  ../configure      &&
  make -C include   &&
  make -C progs tic &&

popd &&

./configure --prefix=/usr                \
            --host=$TGT                  \
            --build=$(./config.guess)    \
            --mandir=/usr/share/man      \
            --with-manpage-format=normal \
            --with-shared                \
            --without-debug              \
            --without-ada                \
            --without-normal             \
            --enable-widec &&

make                                                           &&
make DESTDIR=$SAROOTFS TIC_PATH=$(pwd)/build/progs/tic install &&

echo "INPUT(-lncursesw)" > $SAROOTFS/usr/lib/libncurses.so &&

cd .. &&
rm -rf ncurses-{{ versions.ncurses }}
```
