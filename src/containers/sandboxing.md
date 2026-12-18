# Sandboxing and isolation

## Privileged instructions

For as long as there have been multiprocessing operating systems, there has been a need to provide some level of isolation between processes.

At the instruction level, most processors provide a notion of privileged instructions. In a Linux system, these are instructions only the kernel is allowed to execute. This is the reason for system calls. Userspace processes cannot perform certain operations themselves, and instead utilize the system call interface to ask the kernel to do it. The kernel attempts to keep track of what process owns what resources, and enforces a certain level of resource isolation to prevent one process from corrupting resources owned by another. In particular, each userspace process gets its own private address space in virtual memory, and other than the kernel, no other process is allowed to read from or write to this memory.

### CPU rings

Most processor architectures come with what are called *protection rings*. In x86, Ring 0 is where the kernel executes instructions to directly control hardware. Ring 3 is where most userspace applications execute unprivileged instructions, and rings between these provide varying levels of privilege between absolute and none. Unix and Windows systems, however, tend to only use ring 0 and ring 3, giving all possible privileges to the kernel and allowing nothing but unprivileged instructions to be executed by userspace processes. [^1]

## Filesystem, network, and other devices

Other resources are inherently shared to some extent. Most notably, this includes the filesystem and network, but also other devices. Filesystem isolation and security is provided in Linux by user-based access control lists. [^2] The weakness of this approach is that one user can run many processes, and nothing is stopping one of those from clobbering files required by another. This is a vulnerability especially in Linux because the kernel exposes all hardware resources to userspace using the file as the basic unit of abstraction. [^3]

There is also the issue of port contention. In order to know where to dispatch packets from the network, the kernel can only allow one process to listen on each port. This makes it impossible to run multiple ftp or http servers, for instance.

There is also nothing stopping a process from simply DOSing the rest of the system, by filling the filesystem or using every available CPU cycle.

## Sandboxing

What is needed is some way to give a process its own sandbox, an isolated set of resources with which it can do whatever it wants, with assurance it cannot clobber or exhaust resources needed by other processes.

---

[^1]: While a useful approximation for pedagogical purposes, it is not strictly true that even the kernel can perform all possible machine operations. Many device vendors include management modules that execute instructions via side channels the currently booted system doesn't have access to, usually for the purpose of automating hardware-level administrative tasks and firmware updates across data centers. This includes technologies like the Intel Remote Management Module on Intel CPUs and the Intelligent Platform Management Interface found on many enterprise and server-grade motherboards.

[^2]: User-based access control in which users choose themselves who can do what with files they own is known as *Discretionary Access Control* and is the basis of Linux security. However, Linux augments this with a finer-grained system of capabilities such as `CAP_DAC_OVERRIDE`, which is what allows the superuser to perform any operation on any file owned by any user, and individual executables and processes can be granted the same capability to effectively ignore access control lists. Linux file permissions also include the `SETUID` bit, which allows executables to run as the owner of the file regardless of which user invoked it, which may grant root capabilities to an executable not run as root. This is how commands like `sudo` work. Linux with `SELinux` or `AppArmor` enabled can also use *Mandatory Access Control*, which is a very different security model whereby access to any resource from any source can be restricted on a much more fine-grained source-to-resource basis that is controlled by policies that users cannot set or override.

[^3]: As with the rest of this section, this is only *mostly* true. In particular, network devices are not exposed as files.
