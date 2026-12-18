# Tar

[Tar Home Page](https://www.gnu.org/software/tar/)

### Description

> GNU Tar provides the ability to create tar archives, as well as various other kinds of manipulation. For example, you can use Tar on previously created archives to extract files, to store additional files, or to update or list files which were already stored. 

### Build commands

```sh
tar xf $BUILDROOT/src/tar-{{ versions.tar }}.tar.xz &&
cd      tar-{{ versions.tar }}                      &&

./configure --prefix=/usr \
            --host=$TGT   \
            --build=$(build-aux/config.guess) &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf tar-{{ versions.tar }}
```
