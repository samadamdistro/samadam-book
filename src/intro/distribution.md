# What is a Linux Distribution?

Wikipedia has a reasonably good definition in the intro to its page [Linux distribution](https://en.wikipedia.org/wiki/Linux_distribution).

The key elements are:
- The Linux kernel
- Core libraries and system utilities
- Other applications

The core libraries and utilities will typically include, minimally:
- A C standard library, usually `glibc`
- `GNU coreutils`
- A package manager
- A bootloader
- An init system

Other applications will usually include, if not headless, a desktop environment and some desktop applications, such as a web browser, a file manager, a graphical terminal emulator, and probably things like a graphical text editor, possibly an office suite, and viewers, players, and possibly editors for images, video, and audio files.

## GNU

The [GNU project](https://www.gnu.org/software/software.html) provides a set of packages that together constitute a complete operating system. The name is recursively defined as "GNU's Not Unix." However, the purpose of the `GNU` project itself was originally to create a complete operating system compatible with Unix, but entirely composed of free software. A complete `GNU` system also includes non-`GNU` project but still free software, in particular `TeX` [^1] and the `X` window system.

For an implementation of a pure `GNU` system, there is [GNU Guix](https://guix.gnu.org/), which provides its own package manager to acquire and install all other `GNU` software, including by an unprivileged user, and also includes integrated solutions for transactional upgrades and rollbacks.

`GNU` provides a free version of the Linux kernel called `linux-libre`, which scrubs the non-free drivers, though `GNU` the operating system also implements its own version of a Unix kernel called `Hurd`, which is not the same as `Linux`. [^2]

## GNU/Linux

Linux by itself is just a kernel. An operating system kernel provides APIs to other programs that provide access to hardware resources such as memory, storage, and IO devices. Typically, a modern kernel will also support multiprocessing, meaning it allows the system to run many processes concurrently, keeping track of the state of each and the ownership state of all shared hardware resources, scheduling and managing these in the background.

A kernel *can* also provide user-facing applications, and projects that do this are called *unikernels*, which tends to mean a single application built directly into the kernel as the only application it can run. Linux can be used as the kernel component to a unikernel, and I will show you how to do this as one of the `Samadam` reference implementations.

Linux on its own, however, provides no built-in applications. This is why you will see most Linux distributions referred to as "GNU/Linux," as they combine the Linux kernel with `GNU` userspace applications. In practice, most, if not all, Linux distributions also include non-`GNU` applications, but `GNU` applications tend to take up more of the userspace than any other single suite or project, especially if `GNOME` is used as the desktop environment.

## Non-GNU Linux

There are OS distributions using Linux as the kernel but not using `GNU` userspace applications. The most popular of these is easily Android. Alpine Linux is a quite popular distribution to use as a container image base, and uses the Linux kernel with `musl` and `BusyBox` as the C library and core system utilities, respectively.

It is somewhat confusing and unfortunate that one of these calls itself "Linux" and the other does not, when they are both equally Linux and equally not-Linux, but the reality is naming is often a matter of branding more than attribution.

---

[^1]: [TeX](https://www.tug.org/) is typesetting software originally created by Donald Knuth in 1978, which sees widespread use in academia due to strong support for mathematical formulae. It is commonly used to render pdf documentation as well.

[^2]: `Hurd` can boot and drive the `GNU` userspace and there are usable distributions based on it, but it is not considered a suitable production kernel and is largely used for tinkering and research. After more than 30 years in development, it has not reached release 1.0 yet.
