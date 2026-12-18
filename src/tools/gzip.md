# Gzip

[Gzip Home Page](https://www.gnu.org/software/gzip/)

### Description

> GNU Gzip is a popular data compression program originally written by Jean-loup Gailly for the GNU project. Mark Adler wrote the decompression part.

### Build commands

```sh
tar xf $BUILDROOT/src/gzip-{{ versions.gzip }}.tar.xz &&
cd      gzip-{{ versions.gzip }}                      &&

./configure --prefix=/usr \
            --host=$TGT &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd .. &&
rm -rf gzip-{{ versions.gzip }}
```
