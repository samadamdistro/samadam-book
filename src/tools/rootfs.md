# Enter the new rootfs

To create a fully isolated container to build the remaining tools in, we use the `bubblewrap` package. This tool is normally used as part of the `flatpak` packaging system to create sandboxes for untrusted desktop applications.

Run the following command to create and enter a container rooted at `$SAROOTFS`:

```sh
env -i bwrap --unshare-all                    \
      --uid 0                                 \
      --gid 0                                 \
      --bind     $SAROOTFS /                  \
      --ro-bind  $BUILDROOT/src /src          \
      --dev      /dev                         \
      --mqueue   /dev/mqueue                  \
      --proc     /proc                        \
      --tmpfs    /tmp                         \
      --hostname samadam                      \
      --setenv   PS1    '(sarootfs) \u:\w\$ ' \
      --setenv   TERM   "$TERM"               \
      --setenv   HOME   "/tmp"                \
      --setenv   LC_ALL "POSIX"               \
      --setenv   MAKEFLAGS "-j$(nproc)"       \
     bash --login +h
```

### Explanation of options

`env -i`

Run `bwrap` in a clean environment.

`--unshare-all`

Unshare all namespaces.

`--uid 0`

Use uid 0 in the new user namespace.

`--gid 0`

Use gid 0 in the new user namespace.

`--bind $SAROOTFS /`

Bind mount `$SAROOTFS` to `/` in the new mount namespace.

`--ro-bind $BUILDROOT/src /src`

Bind mount the source directory read-only in the new mount namespace at `/src`

`--dev /dev`

Mount new `devtmpfs` on `/dev`

`--mqueue /dev/mqueue`

Mount new `mqueue` on `/dev/mqueue`

`--proc /proc`

Mount `procfs` at `/proc`

`--tmpfs /tmp`

Mount `tmpfs` at `/tmp`

`--hostname samadam`

Assign hostname `samadam` in the new UTS namespace.

`--setenv VAR VAL`

Set environment variables in new process.

`bash --login +h`

The process to launch in the new PID namespace. By default, `bwrap` creates a parent PID 1 and then launches the command specified as PID 2.
