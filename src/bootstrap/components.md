# System components

The [Oil Shell](https://www.oilshell.org) project published a blog post in 2018 on the lessons learned from developing a shell parser by testing on script sets intended to bootstrap Linux distributions from scratch. I will reproduce parts of it here.

> ## What Is a Linux Distro?
> 
> I didn't understand how Linux distros worked until pretty recently. It's useful to think of them as having (at least) these four components:
>
> - A set of source tarballs from "upstream" sources: e.g. GNU, Linux, Apache, or LLVM.
> - A "meta" build system that turns source tarballs into binary packages. This build system invariably uses shell scripts. Sometimes GNU make is used; sometimes Python is used; but there are always shell scripts.
> - A script to create the root file system — i.e. to "bootstrap" the system so that it can build its own packages.
> - A package manager that allows end users to install binary packages. For Debian-derived systems, this is apt; for Red Hat-derived systems (CentOS, Fedora, etc.), it's yum.
>
> [Success with Aboriginal, Alpine, and Debian Linux](https://www.oilshell.org/blog/2018/01/15.html)

The upstream sources of software are roughly the same for all distributions, differing in terms of:
- How many distinct software projects are packaged for the distro
- How software projects are broken into installable components
- To what extent packages are patched before building

For instance, Debian tends to quite heavily patch its packages compared to upstream, both for compatibility but also to backport fixes since the stable channel usually supports old versions much longer than the upstream project maintainers. Arch, on the other hand, has a policy of staying as close to upstream as possible. Debian has a policy of breaking up packages such as to install headers and static libraries separately in a `<project>-dev` package, whereas the main executables and shared libraries are in the main `<project>` package. Arch, on the other hand, usually includes parts of the project needed to build against it along with the runtimes, with the most noteworthy exception being Linux itself, which has headers in a separate package.

## Organization of the book

This book focuses on detailing the process of building out the latter three bullet points. Organization of the book follows the organization of the system itself. 

### Naming conventions

In creating tools, we will follow a very simple and predictable naming convention roughly following the subject verb object sentence structure. This results in a `command` `subcommand` `action` calling convention interface similar to `git` and `kubectl`, which is a bit different from what you normally see in distro tooling, allowing for modularity and extensibility while still keeping a single, unified, predictable interface.

### System bootstrapping

The first part of the book focuses on the second bullet point, how to create the initial system from a pre-existing host, gradually gaining independence from the host until the initial version of a minimal independent system can bootstrap itself. Most of the inspiration for how we do this comes from Linux From Scratch and the [buildroot](https://buildroot.org) project.

### Package build system

The second part of the book focuses on creating a build system for turning upstream sources into installable packages. Inspiration here comes mostly from Debian's `dpkg-buildpackage`, Redhat's `rpmbuild`, and Arch's `makepkg`.

### Package management system

The third part of the book focuses on creating a package manager. Inspiration here comes from Debian's `apt`, Redhat's `yum` and SuSE's `zypper`, and Arch's `pacman`.

For packaging, we will use a fine-granularity packaging that will make it simple to get exactly what you want:

- `<package>-bin`: main executables if package provides them
- `<package>-libs`: shared libraries if package provides them
- `<package>-staticlibs`: static libraries if package provides them
- `<package>-doc`: documentation for the package
- `<package>-headers`: header files
- `<package>-debug`: debug symbols stripped from executables and libraries
- `<package>`: meta-package including `<package>-bin`, `<package>-libs`, and `<package>-doc`
- `<package>-devel`: meta-package include `<package>` as well as `<package>-headers`

### Additional components

The fourth and fifth parts of the book add to what Oil Shell considers to be the minimal components that make up a distribution, which are, respectively, creating a bootable live system image that can be used to install the system onto new devices, and creating a more complete configuration manager that goes beyond package management. Inspiration for the live boot media comes mostly from Arch's `archiso` and `arch-install-scripts`, and the inspiration for configuration management comes mostly from `cloud-init` and `ansible`.
