# Create the root filesystem

At this point, creating the entire root filesystem we'll build the initial toolchain in is just a matter of extracting the archive members from the filesystem package.

First, we need to create a place to do this. In Linux From Scratch, a raw disk partition is used, but we will opt for a plain directory to serve as the rootfs for a lightweight container. Then we use the package we just created to bootstrap the initial rootfs. We additionally need the `tools/` directory to place the temporary versions of the cross-compile toolchain executables.

```sh
mkdir -pv $SAROOTFS/tools &&

tar    xf $BUILDROOT/src/filesystem-{{ versions.filesystem }}.tar.xz \
      -C  $SAROOTFS
```

If you check the directory contents, it should now look something like this:

```
ls -lh $SAROOTFS
```
```
total 4.0K
lrwxrwxrwx  1 adam adam    7 Jul 26 20:20 bin -> usr/bin
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 boot
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 dev
drwxr-xr-x  5 adam adam 4.0K Jul 26 20:20 etc
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 home
lrwxrwxrwx  1 adam adam    7 Jul 26 20:20 lib -> usr/lib
lrwxrwxrwx  1 adam adam    7 Jul 26 20:20 lib64 -> usr/lib
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 mnt
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 opt
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 proc
drwxr-x---  2 adam adam    6 Jul 26 20:20 root
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 run
lrwxrwxrwx  1 adam adam    7 Jul 26 20:20 sbin -> usr/bin
drwxr-xr-x  4 adam adam   29 Jul 26 20:20 srv
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 sys
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 tmp
drwxr-xr-x  2 adam adam    6 Jul 26 20:20 tools
drwxr-xr-x  8 adam adam  105 Jul 26 20:20 usr
drwxr-xr-x 11 adam adam  150 Jul 26 20:20 var
```

Now we can begin building the toolchain for creating our first set of packages.
