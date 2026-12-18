# coreutils

[coreutils Home Page]()

### Description

> The GNU Core Utilities are the basic file, shell and text manipulation utilities of the GNU operating system. These are the core utilities which are expected to exist on every operating system. 

### Build commands

```sh
tar xf $BUILDROOT/src/coreutils-{{ versions.coreutils }}.tar.xz &&
cd      coreutils-{{ versions.coreutils }}                      &&

./configure --prefix=/usr                     \
            --host=$TGT                       \
            --build=$(build-aux/config.guess) \
            --enable-install-program=hostname \
            --enable-no-install-program=kill,uptime &&

make                           &&
make DESTDIR=$SAROOTFS install &&

mkdir -pv $SAROOTFS/usr/share/man/man8 &&

mv    -v $SAROOTFS/usr/share/man/man1/chroot.1 $SAROOTFS/usr/share/man/man8/chroot.8 &&
sed   -i 's/"1"/"8"/'                          $SAROOTFS/usr/share/man/man8/chroot.8 &&

cd .. &&
rm -rf coreutils-{{ versions.coreutils }}
```
