# Base package list

The three initial package groups we want are `base`, `base-build`, and `base-test`. The bootstrap system will need all of these.

## base package group

The [POSIX specification](https://pubs.opengroup.org/onlinepubs/9699919799/) directly lists the minimal requirements in terms of a shell and utilities that programs can expect to have present on a compliant system. The full list of expected utilities is provided [here](https://pubs.opengroup.org/onlinepubs/9699919799/idx/utilities.html). Note, however, that full POSIX-compliance is typically not seen in very many Linux distros, in part because some of these utilities are fairly outdated. In a `GNU`-based system, most of these are found in the following packages:
- `bash`
- `bc`
- `binutils`
- `bison`
- `Coreutils`
- `Diffutils`
- `file`
- `Findutils`
- `flex`
- `gawk`
- `glibc`
- `grep`
- `tar`
- `gzip`
- `M4`
- `make`
- `man-db`
- `man-pages`
- `procps-ng`
- `psmisc`
- `sed`

`gcc`'s runtime libraries are required unless all packages that use `GNU` extensions are statically linked with them. `Texinfo` is handy to have around for reading built-in command documentation more detailed than what is provided by `man`. `IPRoute2` and `iana-etc` provide basic utilities to interact with the network. `util-linux` and `kmod` to interact with the kernel and `systemd` as an init system round out most of what we should need. `systemd` brings quite a few dependencies with it.

Most motherboards are going to present the bulk of your devices via the PCI standard, which is why Arch includes `pciutils`. Given the ubiquity of the formats, it is a good idea to include `XZ`, `Zstd`, and `bzip2` in the base as well. Finally, I am personally a big fan of having the `less` pager and `which` utility available, even outside of builds. `shadow` is needed to be able to read and set encrypted passwords. `kbd` provides essential extras for dealing with keyboards. [^1]

Note, however, that many of the POSIX-expected utilities are build tools, and should only be needed on a system where we intend to be building software. These were reasonable to expect historically when it was common to compile software directly on the host you intended to run it on, but in these days of dedicated build servers, it is better to include those in the separate `base-build` package group. These include:
- `binutils`
- `bison`
- `Diffutils`
- `flex`
- `M4`
- `make`

This leads to the following packages for the `base` group (packages not explicitly mentioned above show up here because they are dependencies of `systemd`):
- `acl`
- `bash`
- `bc`
- `bzip2`
- `Coreutils`
- `cryptsetup`
- `db`
- `Dbus`
- `Findutils`
- `file`
- `filesystem`
- `gawk`
- `glibc`
- `grep`
- `gzip`
- `hwids`
- `iana-etc`
- `IPRoute2`
- `kbd`
- `kmod`
- `less`
- `libcap`
- `libelf`
- `libgcc`
- `libgcrypt`
- `libidn2`
- `man-db`
- `man-pages`
- `Ncurses`
- `pciutils`
- `procps-ng`
- `psmisc`
- `readline`
- `sed`
- `shadow`
- `systemd`
- `Texinfo`
- `util-linux`
- `which`
- `XZ`
- `Zstd`

The `base-build` group adds:
- `attr`
- `autoconf`
- `automake`
- `binutils`
- `bison`
- `ca-certificates`
- `c-ares`
- `cURL`
- `Diffutils`
- `gcc`
- `gmp`
- `gettext`
- `GnuPG`
- `GnuTLS`
- `groff`
- `fakeroot`
- `flex`
- `isl`
- `Jinja2`
- `libassuan`
- `libffi`
- `libgpgerror`
- `libksba`
- `libpipeline`
- `libpsl`
- `libssh2`
- `libtool`
- `M4`
- `make`
- `MarkupSafe`
- `meson`
- `mpc`
- `mpfr`
- `nghttp2`
- `ninja`
- `NPth`
- `nspr`
- `nss`
- `OpenSSL`
- `patch`
- `PCRE2`
- `Perl`
- `pinentry`
- `pkgconf`
- `Python`
- `sudo`

The `base-test` group adds:
- `Check`
- `DejaGNU`
- `Expect`
- `TCL`

Finally, the `base-minimal` group, used for the official container image, would be `base` minus `systemd` and dependencies, minus the tools for dealing with hardware and interacting with kernel services:
- `bash`
- `Coreutils`
- `filesystem`
- `gawk`
- `glibc`
- `grep`
- `gzip`
- `libgcc`
- `iana-etc`
- `IPRoute2`
- `less`
- `readline`
- `sed`
- `tar`
- `XZ`

Note that none of these groups includes the package manager because there is no package or name for it yet, but it will be included in the `base` group. `base-minimal` should include the components required to install a package, but not necessarily to build one or to retrieve remote sources and resolve dependencies.

---

[^1]: `kbd`, `kmod`, and `util-linux` are all userspace utilities provided by the Linux kernel developers to call into kernel APIs. All such kernel utility packages can be found at [linux/utils](https://mirrors.edge.kernel.org/pub/linux/utils/).
