# File

[File Home Page](https://www.darwinsys.com/file/)

### Description

> The file command is "a file type guesser", that is, a command-line tool that tells you in words what kind of data a file contains. Unlike most GUI systems, command-line UNIX systems - with this program leading the charge - don't rely on filename extentions to tell you the type of a file, but look at the file's actual contents. This is, of course, more reliable, but requires a bit of I/O.

### Build commands

```sh
tar xf $BUILDROOT/src/file-{{ versions.file }}.tar.gz &&
cd      file-{{ versions.file }}                      &&

mkdir build &&
pushd build &&

  ../configure --disable-bzlib      \
               --disable-libseccomp \
               --disable-xzlib      \
               --disable-zlib &&
  make &&

popd &&

./configure --prefix=/usr \
            --host=$TGT   \
            --build=$(./config.guess) &&

make FILE_COMPILE=$(pwd)/build/src/file &&
make DESTDIR=$SAROOTFS install          &&

cd .. &&
rm -rf file-{{ versions.file }}
```

### Notes

The somewhat convoluted way this is built is because the `file` program needs to be compiled with the `file` command on the build host at the same version as the version being built in order to correctly create the signature file. This may already be the case depending on your system, but pre-compiling just the `file` program and then using it ensures this will be the case.
