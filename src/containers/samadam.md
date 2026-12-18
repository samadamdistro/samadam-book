# Run the samadam bootstrap with unshare

It should be obvious that, once we ensure we have configured `newuidmap` and `newgidmap` to map uids and gids in a child namespace to uids and gids in the parent, that we can do what we just did with the `busybox` container image and run the `samadam` bootstrap while making it look like we are root inside of it, without actually needing to become root, just as we did earlier with `bubblewrap`.

```sh
env -i \
    PS1='(sarootfs) \u:\w\$ '  \
    PATH=/usr/bin              \
    TERM=$TERM                 \
    MAKEFLAGS="-j$(nproc)"     \
    unshare                    \
        -imnpuUCTfrR $SAROOTFS \
        --mount-proc           \
        bash --login +h
```

These flags tell `unshare` to unshare *every* namespace, map the calling user to uid 0 in the new user namespace, and to use the directory found at `$SAROOTFS` as the root of the new filesystem namespace. `--mount-proc` gives us a process table.

Once in, we can manually mount the other filesystems we need:

```sh
mount -t tmpfs  -o nosuid,strictatime,mode=755                       tmpfs  /dev        &&
mkdir -p /dev/{pts,shm,mqueue}                                                          &&
mount -t devpts -o nosuid,noexec,newinstance,ptmxmode=0777,mode=0620 devpts /dev/pts    &&
mount -t tmpfs  -o nosuid,nodev,noexec,mode=1777                     tmpfs  /dev/shm    &&
mount -t mqueue -o nosuid,nodev,noexec                               mqueue /dev/mqueue &&
mount -t sysfs  -o nosuid,nodev,noexec,ro                            sysfs  /sys        &&
mount -t tmpfs  -o nosuid,nodev,noexec,mode=1777 tmpfs  /tmp
```

Then create some essential links:

```sh
ln -s /proc/kcore     /dev/core   &&
ln -s /proc/self/fd   /dev/fd     &&
ln -s  pts/ptmx       /dev/ptmx   &&
ln -s /proc/self/fd/0 /dev/stdin  &&
ln -s /proc/self/fd/1 /dev/stdout &&
ln -s /proc/self/fd/2 /dev/stderr
```

This is enough to get in and play around:

```
(sarootfs) root:/# whoami
root
(sarootfs) root:/# id
uid=0(root) gid=0(root) groups=0(root),65534
```

However, a few things are still missing, such as device files like `/dev/tty`, `/dev/console`, and `/dev/null` that some utilities may rely on. Various hoops can be jumped through to get these without needing to become root, but it is much easier to use a managed container runtime, which will be demonstrated next. Of course, `bubblewrap` also does this for us, which is why we used it earlier.
