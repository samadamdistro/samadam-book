# General notes on build process

## How cross-compiling works

Linux From Scratch has an excellent explainer on cross-compiling [here](https://www.linuxfromscratch.org/lfs/view/systemd/partintro/toolchaintechnotes.html).

The gist is that cross-compiling allows you to compile binary files that will run on a target host from a different build host. Usually, the reason to do this would be compiling directly on the target would be much slower, for instance, if you want to create ARM executables to run on a Raspberry Pi and happen to have a 64-core Threadripper box with a compiler that can target ARM even though it isn't running on ARM.

Like Linux From Scratch, this is *not* what we're doing. Instead, we are simulating cross-compiling, even though we are ultimately targeting the same architecture and feature set that we are building on, in order to create a toolchain that is completely isolated from all dependencies on the host system.

## Where we differ from Linux From Scratch and why

### Bootstrapping from cross-compiler

In Linux From Scratch, you need to do this `n` times on `n` machines to build Linux From Scratch on each. Since `Samadam` will produce an installer that is not part of a separate host system, we will only need to do this once in order to create the cross-compiled tools that will be used to produce the very first version of the installer. Every subsequent build of a new `Samadam` installer can simply be done on an older version, without any need to cross-compile a toolchain to isolate from a host system running a different distro.

### Package Installation

In Linux From Scratch, the process of building and installing packages is, roughly:
1. Download source
2. Extract to some dedicated build tree
3. Apply any provided patches
4. Compile
5. Install to system root

This works fine for building and installing in-place, but it has downsides, including:
- There is no automated way to uninstall
- The packages cannot easily be relocated to a different host

Fundamentally, this results in a non-scalable process, because if you want to install the same packages on multiple hosts, you would need to repeat the same steps on each host, even if the processor architecture and feature set is identical. A more scalable process is to build on dedicated build hosts representing each architecture and feature set you need to support, and then packaging up the results of each build, separating the steps of building, packaging, and installing.

Thus, our process will be:
1. Download source
2. Extract to dedicated build tree
3. Apply patches
4. Compile
5. Install to a package and version-specific cache
6. Create a manifest of installed files
7. Archive the package installation cache
8. Install to target hosts using the archive

This is fairly close to what The Arch Build System does, and is also pretty similar to how Gentoo package management and the BSD ports system works, but I plan to learn some lessons from and improve upon these in ways that will be explained later, including built-in support for other packaging systems.

This process has the advantage of knowing what files are owned by what package, to ease the process of uninstalling and upgrading. To go even further, we could use the strategy of `rpmbuild` and automatically determine dependencies by recording all of the libraries that are linked against during the build, but note that this is an error-prone mechanism for determining dependencies that many organizations disable when building their own rpms.

## Bootstrapping the initial build host and then an installer image

The process used to create the entire system from scratch will rely upon first having an initial build host populated with `Samadam` packages. This initial build host will be used to create an installer image with the full set of packages needed to install a complete system onto an empty host. However, the initial build host needs to be built from something else first. 

The process for creating a new programming language often looks something like this:
1. Create a first pass compiler written in C
2. Compile the first version of your compiler using a pre-existing C compiler
3. Re-write your compiler in its own language
4. Compile the new version of the compiler from the first version written in C

From that point forward, you now have what is known as a bootstrapping compiler, meaning it can compile itself. There is no requirement this needs to be done using C initially, but C compilers are ubiquitous and well-tested. The very first C compilers were first written in assembler, and then re-written in C.

Our process will look much like that. The analogous steps are:
1. Create an initial toolchain needed to build `Samadam` packages on a pre-existing Linux system
2. Use this temporary first-pass toolchain to create a `Samadam` installer image and package manager
3. Use the installer image to create the first pure `Samadam` build host
4. Use the first pure `Samadam` build host to build the first complete set of packages

## Note on First Build Pass

Our first pass to create the initial toolchain will look much the same as the process used in Linux From Scratch. Rather than create installable packages on the first pass, we first build up the set of tools needed to create packages in a clean directory that can be used as a system root independent of the original host. So the first pass builds of the minimal required toolchain are done in-place and do not involve packaging. Where we differ from Linux From Scratch is that, since we ultimately intend to create a system that does not have to run on the same physical machine it was built on, we will do this in a directory eventually used as the root filesystem for an isolated container, rather than on a dedicated disk partition.
