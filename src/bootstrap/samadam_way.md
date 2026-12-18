# The Samadam Way

We will start out in much the same manner as Linux From Scratch at first. Where we will deviate is, rather than build the entire system in-place once we have a minimal cross-compiled toolchain, we will instead use the minimal toolchain to create a bootable disk image with a more complete toolchain that can then be used to build and install the `Samadam` distribution. This toolchain will constitute a minimal live installer image.

Additionally, rather than building and installing in-place, once we have the required build toolchain, we will build relocatable packages.

These are arguably defining features of a Linux *distribution*, providing an installer image and a package manager. This means that, ultimately, a user does not need a host system at all. In fact, by including the tools to create the installer image in the installer image, the creator of the installer image will also not need a host system, except the very first time. Additionally, a user will not need to externally acquire the sources and installation instructions for the software required to create a complete system.

There will be no need to create a new user or mountpoint like in Linux From Scratch. You can simply run all of the commands to perform the initial work as your own user in your home directory.
