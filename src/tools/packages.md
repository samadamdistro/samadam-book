# Package list

The packages we need to cross-compile on the initial build host are:
- `M4`
- `ncurses`
- `Bash`
- `coreutils`
- `diffutils`
- `File`
- `Findutils`
- `Gawk`
- `Grep`
- `Gzip`
- `Make`
- `Patch`
- `sed`
- `sudo`
- `tar`
- `XZ`
- `util-linux`

Finally, we re-compile `Binutils` and `gcc` with themselves and install them to their final locations on the new root filesystem.
