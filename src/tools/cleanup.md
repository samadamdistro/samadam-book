# Clean up and save the bootstrap toolchain

Here we will do roughly the same thing as Linux From Scratch:
- Remove the temporary cross-compiler tools
- Remove the `libtool` .la files
- Strip all of the executables
- Backup the system

First, exit the container. Then:

```sh
rm -rf $SAROOTFS/tools                                 &&    
find   $SAROOTFS/usr/{lib,libexec} -name \*.la -delete &&
strip --strip-debug    $SAROOTFS/usr/lib/*             &&
strip --strip-unneeded $SAROOTFS/usr/{,s}bin/*
```

This should leave behind 1.4G.

At this point, backup the rootfs:

```sh
fakeroot tar -cJpf $BUILDROOT/samadam-bootstrap.tar.xz \
             -C    $SAROOTFS .
```

From this point forward, we will be building and installing relocatable packages.
