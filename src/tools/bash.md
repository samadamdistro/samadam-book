# Bash

[Bash Home Page](https://www.gnu.org/software/bash/)

### Description

> Bash is the GNU Project's shell—the Bourne Again SHell. This is an sh-compatible shell that incorporates useful features from the Korn shell (ksh) and the C shell (csh). It is intended to conform to the IEEE POSIX P1003.2/ISO 9945.2 Shell and Tools standard. It offers functional improvements over sh for both programming and interactive use. In addition, most sh scripts can be run by Bash without modification.

### Build commands

```sh
tar xf $BUILDROOT/src/bash-{{ versions.bash }}.tar.gz &&
cd      bash-{{ versions.bash }}                      &&

./configure --prefix=/usr                   \
            --build=$(support/config.guess) \
            --host=$TGT                     \
            --without-bash-malloc &&

make                           &&
make DESTDIR=$SAROOTFS install &&

cd ..             &&
rm -rf bash-{{ versions.bash }} &&

ln -sv bash $SAROOTFS/bin/sh
```

### Notes

For now, we are allowing `Bash` to use the vendored implementation of `readline` that comes bundled with the source tree. When we later create true packages, we will build `readline` separately and tell `Bash` to use `readline` from the build host.

The install step of the `Bash` build spits out a list of all the builtins it installs:

```
print
truefalse
sleep
finfo
logname
basename
dirname
fdflags
tty
pathchk
tee
head
mkdir
rmdir
mkfifo
mktemp
printenv
id
whoami
uname
sync
push
ln
unlink
realpath
strftime
mypid
setpgid
seq
rm
accept
csv
cut
```

When using `Bash` as the shell, running these commands uses the built-ins rather than the equivalent separate executables provided by `Coreutils`. POSIX shells will often provide built-in implementations of common utilities for various reasons such as faster implementations, faster load times, and availability independent of a package like `Coreutils`.
