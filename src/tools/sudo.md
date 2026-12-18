# sudo

[sudo Home Page](https://www.sudo.ws/)

Description:

> Sudo (su "do") allows a system administrator to delegate authority to give certain users (or groups of users) the ability to run some (or all) commands as root or another user while providing an audit trail of the commands and their arguments.

Build commands:

```sh
tar xf $BUILDROOT/src/sudo-{{ versions.sudo }}.tar.gz &&
cd      sudo-{{ versions.sudo }}                      &&

./configure --prefix=/usr              \
            --host=$TGT                \
            --libexecdir=/usr/lib      \
            --disable-openssl          \
            --without-pam              \
            --with-env-editor          \
            --with-passprompt="password for %p: " &&

make                                     &&
fakeroot make install DESTDIR=$BUILDROOT &&

cd .. &&
rm -rf sudo-{{ versions.sudo }}
```

Note that we need to use `fakeroot` for the install step because the `sudo` makes the normally reasonable assumption that `sudo` is only going to be installed to the system root and must have files owned by the root user, so it explicitly chown all of the files it installs.

We need to manually configure a user for the new root filesystem we will eventually create:

```sh
echo "$(whoami):x:$(id -u):$(id -u)::/tmp:/bin/bash" >> $BUILDROOT/etc/passwd &&
echo "$(whoami) ALL=(ALL) NOPASSWD: ALL"             >  $BUILDROOT/etc/sudoers.d/samadam
```

The user doesn't have to have the same name as your build user on the host, but it should have the same uid to avoid confused permissions.
