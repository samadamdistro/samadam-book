# Standards

The relevant standards for a Linux-based system include:
- [POSIX.1-2008](https://pubs.opengroup.org/onlinepubs/9699919799/)
- [Filesystem Hierarchy Standard (FHS) 3.0](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html)
- [Linux Standard Base (LSB) 5.0](https://refspecs.linuxfoundation.org/lsb.shtml)

The Free Desktop project also provides a set of [specifications](https://www.freedesktop.org/wiki/Specifications/) under the XDG banner, which stands for "Cross-Desktop Group." These provide guidelines for creating desktop applications that will work across different desktop environments, provided, of course, that the desktop environment itself adheres to XDG standards.

`Samadam` attempts to comply everywhere possible with POSIX and the FHS, but LSB compliance is up to the user. The installer and various flavors of base system reference implementations will include only the minimal set of applications necessary to meet the intentions of each implementation, and will *not* be LSB-compliant out of the box.

Wherever a graphical frontend is provided to `Samadam` software, it will comply with all relevant XDG standards.

## glibc and systemd

The C programming language also has a standard. It can be found on the ISO website [here](https://www.iso.org/standard/74528.html). [^1] Unfortunately, because ISO has decided to charge money to acquire its standards, I have yet to meet a person who has actually read the C standard. `gcc` and `glibc` include many extensions that are not part of the standard, and this has the unfortunate effect that many programs will not work with alternative C libraries. In particular, as [this thread](https://www.openembedded.org/pipermail/openembedded-core/2019-May/282765.html) from the Open Embedded mailing list explains, `systemd` does not work with `musl` C, making it difficult if not impossible to use as an init system for embedded Linuxes.

It is well beyond the scope of creating the `Samadam` project to do anything about this in any core reference implementation, and we will use `systemd` as our init system and `glibc` as our C library. Nothing in the `Samadam` components themselves will rely on `GNU` extensions to the C standard, however, and how to build a system with an alternative init and C library will be covered.

Reference `Samadam` container images, of course, do not require an init system since container images are usually intended to only run a single process. Thus, the `Samadam` official container images will not depend upon `systemd` and `glibc`, and this applies also to unikernel implementations that only need to run a single userspace process.

---

[^1]: ISO working group drafts are published, and the Wayback Machine has a copy of the latest C17 standard [here](https://web.archive.org/web/20181230041359/http://www.open-std.org/jtc1/sc22/wg14/www/abq/c17_updated_proposed_fdis.pdf). You will commonly see ISO C referred to as "ANSI C," because the standard was originally a product of the American National Standards Institute and then later adopted by the International Standards Organization.
