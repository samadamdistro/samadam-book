# Package list

The toolchain to do the cross-compiling consists of:

- `binutils`
- `gcc`
- `Linux API headers`
- `glibc`
- `libstdc++`

Additionally, `gcc` has dependencies on:

- `mpfr`
- `gmp`
- `mpc`

We are using the latest release available at the time of this writing for each package. The Linux kernel is released in different branches, including:
- `mainline`: the latest unreleased version that includes all new features being developed
- `stable`: the latest released version
- `longterm`: old releases kept around for backporting patches

`mainline` is released to `stable`, producing a new minor version, every 2-3 months. We will use the latest *released* version, which means the version on the `stable` branch.
