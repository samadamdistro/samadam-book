# Linux API headers

Linux exposes an API consisting of sanitized headers for the system's C library to use. Here we create and install those into our isolated toolchain buildroot, in order to make them available for the build of `glibc`:

```sh
tar xf $BUILDROOT/src/linux-{{ versions.linux }}.tar.xz &&
cd      linux-{{ versions.linux }}                      &&

make mrproper &&
make headers  &&

find usr/include -name '.*' -delete &&
rm usr/include/Makefile             &&
cp -rv usr/include $SAROOTFS/usr    &&

cd .. &&
rm -rf linux-{{ versions.linux }}
```
