# glibc

[GNU C Library Home Page](https://www.gnu.org/software/libc/)

### Description

> The GNU C Library project provides the core libraries for the GNU system and GNU/Linux systems, as well as many other systems that use Linux as the kernel. These libraries provide critical APIs including ISO C11, POSIX.1-2008, BSD, OS-specific APIs and more. These APIs include such foundational facilities as `open`, `read`, `write`, `malloc`, `printf`, `getaddrinfo`, `dlopen`, `pthread_create`, `crypt`, `login`, `exit` and more.

### Build commands

```sh
tar xf $BUILDROOT/src/glibc-{{ versions.glibc }}.tar.xz &&
cd      glibc-{{ versions.glibc }}                      &&

patch -Np1 -i $BUILDROOT/src/glibc-{{ versions.glibc }}-fhs-1.patch &&

sed 's/amx_/amx-/' -i sysdeps/x86/tst-cpu-features-supports.c &&

mkdir build &&
cd    build &&

../configure                                \
      --prefix=/usr                         \
      --host=$TGT                           \
      --build=$(../scripts/config.guess)    \
      --enable-kernel=4.4                   \
      --with-headers=$SAROOTFS/usr/include &&

make                           &&
make DESTDIR=$SAROOTFS install &&

sed '/RTLDLIST=/s@/usr@@g' -i $SAROOTFS/usr/bin/ldd                &&
ln  -sfv ld-linux-x86-64.so.2 $SAROOTFS/usr/lib/ld-lsb-x86-64.so.3 &&

cd ../.. &&
rm -rf glibc-{{ versions.glibc }}
```

### Verify

At this point, as in Linux From Scratch, we will want to sanity check the toolchain. Running:

```sh
echo 'int main(){}' > dummy.c
$TGT-gcc dummy.c
readelf -l a.out | grep '/ld-linux'
```

Should produce:

```
[Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
```

If this works, go ahead and delete the files it created:

```sh
rm -f a.out dummy.c
```

### Notes

We differ from Linux From Scratch in the following ways:
- Not bothering to enable support for EOL kernel version
- Not creating symlinks from lib to lib64 since we created the directory itself as a symlink
- Not forcing installation into `/usr/lib` rather than `/usr/lib64` since it is a symlink

The meaning of the non-standard `configure` options:

`--host=$TGT, --build=$(../scripts/config.guess)`

The combined effect of these switches is that Glibc's build system configures itself to be cross-compiled, using the cross-linker and cross-compiler in `$SAROOTFS/tools`.

`--enable-kernel=3.2`

This tells Glibc to compile the library with support for 3.2 and later Linux kernels. Workarounds for older kernels are not enabled.

`--with-headers=$SAROOTFS/usr/include`

This tells Glibc to compile itself against the headers recently installed to the `$SAROOTFS/usr/include` directory, so that it knows exactly what features the kernel has and can optimize itself accordingly.

The patch, borrowed from Linux From Scratch, prevents `glibc` programs from using the non FHS-compliant `/var/db` to store data.
