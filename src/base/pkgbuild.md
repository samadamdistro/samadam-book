# Prototyping a package build system

The approach we are taking is effectively the same as what is described in the Linux From Scratch hints project in the [fakeroot approach](https://www.linuxfromscratch.org/hints/downloads/files/fakeroot.txt) hint.

The steps involved are:
1. Use `fakeroot` to do a DESTDIR installation to a temporary location
2. Possibly hold back user or admin-modified configuration files we don't want to overwrite
3. Copy to final location

The differences between this basic approach and what we plan to do is we want to add some features. For a minimally viable package manager, this will be:
- Caching of package sources
- Caching of build artifacts
- Support for installing binary packages
- Logging and timing of build steps
- Configurable pre and post actions for install, remove, and upgrade
- Splitting packages into sub-packages for libs, static libs, docs, debug symbols, and headers
- Keeping a database of installed packages and their metadata

We will not be quite doing all of this at first, because first we just need a usable complete system that can serve as the bootstrap for creating the final system, including the real package manager. At first, we will not bother to create a separate program and will simply use scripts.
