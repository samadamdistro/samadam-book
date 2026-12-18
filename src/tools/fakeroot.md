# fakeroot

[fakeroot Home Page](https://wiki.debian.org/FakeRoot)

### Description

> Gives a fake root environment , to remove the need to become root for a package build.
>
> fakeroot runs a command in an environment where it appears to have root privileges for file manipulation. This is useful for allowing users to create archives (tar, ar, .deb etc.) with files in them with root permissions/ownership. Without fakeroot one would have to have root privileges to create the constituent files of the archives with the correct permissions and ownership, and then pack them up, or one would have to construct the archives directly, without using the archiver.

### Build commands

```sh
tar --no-same-owner -xf /src/fakeroot_{{ versions.fakeroot }}.orig.tar.gz &&
cd                       fakeroot-{{ versions.fakeroot }}                 &&

sed -i 's/SUBDIRS=doc scripts test/SUBDIRS=scripts test/' Makefile.am &&
sed -i '/doc\/.*Makefile/d' configure.ac                              &&

cp -v doc/*.1 /usr/share/man/man1 &&

rm -r doc    &&
./bootstrap  &&

./configure --prefix=/usr                 \
            --libdir=/usr/lib/libfakeroot \
            --disable-static              \
            --with-ipc=sysv &&

make         &&
make install &&

cd .. &&
rm -rf fakeroot-{{ versions.fakeroot }}
```

### Notes

The doc subdir is deleted because `fakeroot` relies upon `po4a` to build foreign translations of the man pages. It is not worth pulling in all the `Perl` modules and `docbook-xsl` required to use `po4a` at this point, so we just copy the English version of the man pages to the system location directly without building the translations.
