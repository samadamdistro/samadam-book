# Prerequisites

Our first pass at creating a cross-compiled toolchain to build the installer image will require at least the same prerequisites as Linux From Scratch present on the initial host system:

- `bash`
- `binutils`
- `bison`
- `bzip2`
- `coreutils`
- `diffutils`
- `findutils`
- `gawk`
- `gcc`
- `glibc`
- `grep`
- `gzip`
- `linux`
- `m4`
- `make`
- `patch`
- `Perl`
- `Python`
- `sed`
- `tar`
- `texinfo`
- `xz`

Additionally, we need `wget` for downloading sources and `bubblewrap` to create a container in a user namespace to isolate the root filesystem we will be using to bootstrap the new system. `fakeroot` is required to create tarballs with archive members owned by root without needing to escalate privileges of the build user.

Optionally, to verify package signatures, you need the `gpg` CLI tool from the `GnuPG` package, as well as the public key of the `GNU` packagers. I will not demonstrate signature verification of the tarballs because, frankly, the `GNU` developers have not made it particularly easy to find their public keys. When an example public repo for `Samadam` is eventually created, public key signatures will be provided on the same web page listing as the packages themselves, so it will not be necessary to hunt these down.

Most of these packages come standard with any Linux distribution, and the build tool extras will likely be provided by meta-packages or package groups like `build-essential` in Debian and `base-devel` in Arch, or they can be individually acquired.

Although not strictly needed for anything, I strongly recommend also installing `tree` as it makes it much easier to verify that the directory structures you are trying to create are created correctly.
