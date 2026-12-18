# util-linux

[util-linux Home Page](https://www.kernel.org/)

### Description

> util-linux is a random collection of Linux utilities

The maintainers do not provide a particularly good description, but we will see later that this package contains virtually all of the common system utilities used to interact with and create filesystems and devices.

### Build commands

```sh
tar --no-same-owner -xf /src/util-linux-{{ versions.util_linux }}.tar.xz &&
cd                       util-linux-{{ versions.util_linux }}            &&

./configure --libdir=/usr/lib    \
            --disable-chfn-chsh  \
            --disable-login      \
            --disable-nologin    \
            --disable-su         \
            --disable-setpriv    \
            --disable-runuser    \
            --disable-pylibmount \
            --disable-static     \
            --without-python     \
            runstatedir=/run

make                 &&
make install || true &&

cd .. &&
rm -rf util-linux-{{ versions.util_linux }}
```

### Notes

The attempt to `chgrp` to `tty` for `/bin/wall`, a utility for sending messages to all logged in users, will fail in this environment, even if we manually add the group, so we just let the installation proceed since all of the utilities still successfully install.

Some rigamarole to map gid 5 in the user namespace to gid 5 in the parent could possibly make this work, but is not worth it as the point of having named groups at all is to avoid relying on specific gids. It is thus better to handle this during the real installation.
