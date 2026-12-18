# Creating the build environment

## Host Target Triplet

Linux From Scratch sets this to `x86_64-lfs-linux-gnu` (on a 64-bit build host). What this is actually set to on your host system depends on the distribution and on your machine architecture. Arch sets it to `x86_64-pc-linux-gnu` (again for 64-bit x86 CPUs). The important thing is that, for the purpose of creating a cross-compile toolchain, it be set to some value different from the host system. You can find what it is set to on your system by running `gcc -dumpmachine`. [^1]

## Set environment variables

To be able to copy/paste the commands exactly, you'll want to set the variables below in your environment.

### Parallel Build Jobs

Each of these packages should support parallel `make` jobs, so on a build host with a multicore processor, you can significantly speed up this process by setting `MAKEFLAGS="-jN"` for some `N` greater than 0. I have typically experienced that full hyperthread subscription seems to work well for most builds, which is `N` = `# of cores x 2`. This number can be found using the `nproc` command.

Where parallel build jobs are known to be problematic, the provided build commands will manually set `-j1` to serialize `make`.

*WARNING: Unless you have chosen to perform the installer build in a directory named "sabuildroot" that does not yet exist or is empty, do not copy and paste the code below blindly. Change the path to the actual path you want to use, especially if running through the bootstrap a second time.*

```sh
set +h
umask 022
export LC_ALL=POSIX
export TGT=x86_64-samadam-linux-gnu
export BUILDROOT=$HOME/sabuildroot
export SAROOTFS=$BUILDROOT/sarootfs
export PATH=$SAROOTFS/tools/bin:$PATH
export CONFIG_SITE=$SAROOTFS/usr/share/config.site
export MAKEFLAGS="-j$(nproc)"
```

### Create the initial build tree

```sh
mkdir      -pv $BUILDROOT/{src,build} &&
sudo mount -vt  tmpfs tmpfs $BUILDROOT/build
```

---

[^1]: As explained in Linux From Scratch, the target triplet has not necessarily been a triplet for some time, but the name has persisted. It consists of `<CPU family>-<vendor>-<operating system>`, but in many cases, "operating system" consists of two parts. `linux-gnu` indicates a Linux kernel and GNU userspace tools, most importantly the GNU C library. A `musl` implementation of a Linux system would use the operating system identifier `linux-musl`. The vendor can also be left out, but in most cases where a vendor does not explicitly set a value, it will just be set to `unknown`.
