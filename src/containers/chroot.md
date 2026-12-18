# chroot

A crude way to give a process its own view of the filesystem is the `chroot` system call. The `chroot` command (part of `Coreutils` in a `GNU` system) provides access to this call from the command line and allows a privileged user to run a process using a directory other than `/` as the system root for that process. This technique is commonly used by build systems to provide isolated, clean build environments, where the toolchain has access to only a common set of identical base files, plus the specific buildtime dependencies of each package, making the builds more repeatable than if they depended directly on the main host, which is likely to be constantly changing.

A chroot, however, doesn't provide much isolation beyond that, and it is easily possible to break out of.
