# Motivating the initial packages

## Tools needed to cross-compile

To perform cross-compiling, you minimally need a compiler, assembler, and linker. In the `GNU` system, these are provided by `gcc`, the GNU Compiler Collection, and `binutils`, respectively. Additionally, these tools are not entirely self-contained and depend on the presence of a C library on the build host. A C library depends upon kernel headers to be able to call into the kernel for system-level functionality.

Thus, the more or less canonical build order you will see for cross-compilers is:
1. `binutils`
2. `gcc` using cross-`binutils`
3. `Linux` kernel headers
4. `libc` using cross-`gcc` and cross-`binutils`

Optionally, if you need support for C++ on your target system, you will then need to build `libstdc++` separately from the first build of `gcc`, because it depends on `libc` and needs to be built after it. Because we are ultimately aiming for a fairly complete system that will require C++, we will include a cross-`libstdc++`. It should be possible if desired to create a more minimal system that only supports C, for instance, using `BusyBox`, which only uses C++ in the graphical kconfig tool, which depends upon QT. This would likely be sufficient for network appliances and embedded device controllers, but C++ is a hard requirement for any graphical tooling.

## A minimal build toolchain

We thus have a more or less canonical toolchain needed to perform the cross-compiling, but what is the minimal set of tools we need to build with the cross-compiler and linker? Remember that the goal is to build only what is necessary to begin creating relocatable packages with no dependencies on the original host system. A decent place to start is the `GNU` coding standard's section on [Utilities in Makefiles](https://www.gnu.org/prep/standards/standards.html#Utilities-in-Makefiles). If the `GNU` core packages are following these guidelines, the tools listed here are what we need. This includes all of the following utilities:

- `ar`
- `awk`
- `bison`
- `cat`
- `cc`
- `chgrp`
- `chmod`
- `chown`
- `cmp`
- `cp`
- `diff`
- `echo`
- `egrep`
- `expr`
- `false`
- `flex`
- `grep`
- `install`
- `install-info`
- `ld`
- `ldconfig`
- `lex`
- `ln`
- `ls`
- `make`
- `makeinfo`
- `mkdir`
- `mknod`
- `mv`
- `printf`
- `pwd`
- `ranlib`
- `rm` 
- `rmdir`
- `sed`
- `sleep`
- `sort`
- `tar`
- `test`
- `texi2dvi`
- `touch`
- `tr`
- `true`
- `yacc`

Additionally, you need some POSIX-compliant shell and compression tools for whichever types of compression you want your system to support.

Our task thus simplifies to finding packages that provide all of these utilities. Using a `GNU` toolchain, the required packages, along with what they provide, are:

- `binutils`: 
	- `ar`
	- `ld`
- `gcc`:
	- `cc` is a symlink to `gcc`
- `glibc`: 
	- `ldconfig`
- `bash`:
	- `sh` is a symlink to `bash`
- `coreutils`:
	- `cat`
	- `chgrp`
	- `chmod`
	- `chown`
	- `cp`
	- `echo`
	- `expr`
	- `false`
	- `install`
	- `ln`
	- `ls`
	- `mkdir`
	- `mknod`
	- `mv`
	- `printf`
	- `pwd`
	- `rm`
	- `rmdir`
	- `sleep`
	- `sort`
	- `test`
	- `touch`
	- `tr`
	- `true`
- `diffutils`:
	- `cmp`
	- `diff`
- `grep`:
	- `grep`
	- `egrep` is a convenience script for running `grep -E`
- `gawk`: 
	- `awk` is a symlink to `gawk`
- `bison`:
	- `bison`
	- `yacc` is a symlink to `bison`
- `flex`:
	- `flex`
	- `lex` is a symlink to `flex`
- `make`:
	- `make`
- `sed`:
	- `sed`
- `tar`:
	- `tar`
- `texinfo`:
	- `install-info`
	- `makeinfo`
	- `texi2dvi`

For compression utilities, `gzip` and `xz` are sufficient to support decompression of the source tarballs the `GNU` and `Linux` sources will provide. Additionally, `gettext` is required to enable native language support in the `GNU` packages that provide it, `readline` [^1] and `ncurses` are required to make full use of the terminal and build `bash` with a complete feature set, and `patch` is required to enable patching in the build process.

Though not listed above, many of the `GNU` builds also rely upon macro expansion in their Makefiles and the ability to utilize the locate db and libmagic to find files and determine file types in their configure scripts, so taking a hint from Linux From Scratch, we add `M4`, `File`, and `Findutils`. `Texinfo` also has a build dependency on `Perl`, which means we need to include `Perl` in the initial list as well.

In order to enable building as an unprivileged user, we add `fakeroot`. `fakeroot` does not provide a `configure` script in its distribution tarball and instead requires the autotools toolchain to generate it, so we will need `libtool`, `autoconf`, and `automake`. `fakeroot` also depends upon `util-linux` and `libcap`, which in turn depends on `attr` and `acl`.

This results in the complete list of minimal packages required before we can bootstrap an initial build host as the following:
- `acl`
- `attr`
- `autoconf`
- `automake`
- `Bash`
- `bison`
- `Binutils`
- `coreutils`
- `diffutils`
- `fakeroot`
- `File`
- `Findutils`
- `flex`
- `Gawk`
- `gcc`
- `gettext`
- `glibc`
- `Grep`
- `Gzip`
- `libcap`
- `libtool`
- `Linux`
- `M4`
- `Make`
- `Ncurses`
- `Patch`
- `Perl`
- `sed`
- `tar`
- `texinfo`
- `XZ`

---

[^1]: `readline` is provided as a vendored submodule of `bash` if not present on the build host, so we will not bother to build it separately at first.
