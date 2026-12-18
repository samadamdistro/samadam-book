# Linux namespaces and cgroups

## Namespaces

The Linux analogy to the BSD jail is the kernel namespace. A namespace in Linux virtualizes and isolates the process IDs, users, filesystem view, network, and other resources. A process running in a namespace can only see the resources of that namespace. As with a jail, a namespace can get its own hostname and its own IP address. Namespaces were first introduced to Linux in 2002.

## cgroups

Building on the isolation provided by namespaces, cgroups were introduced to Linux in 2007. cgroups provide resource limits to groups of processes. cgroups also added new capabilities to prioritize, control, and account for resource usage.

These features of the kernel were first combined by `LXC` or Linux Containers in 2008, to provide exactly this. A Linux Container is assigned to both a cgroup *and* a namespace.

## Types of namespaces

As of kernel release 5.13, the following types of namespaces now exist in Linux:

#### mount namespace

Mounting and unmounting filesystems does not affect the rest of the system, except where explicitly marked as shared with `mount --make-shared`

#### UTS namespace

Setting hostname or domainname does not affect the rest of the system.

#### IPC namespace

The process will have an independent namespace for POSIX and System V message queues, semaphore sets, and shared memory segments.

#### network namespace

The process will have independent IPv4 and IPv6 stacks, routing tables, firewall rules, sockets, etc.

#### PID namespace

The process will have its own PID-to-process mapping.

#### cgroup namespace

The process will have its own virtualized view of cgroups.

#### user namespace

The process will have its own set of UIDs, GIDs, and capabilities.

#### time namespace

The process can have a distinct view of `CLOCK_MONOTONIC` and/or `CLOCK_BOOTTIME`.

## Creating a namespace

The ability to create a namespace is exposed from the kernel to userspace via the `unshare` system call, and to the shell via the `unshare` command, which is part of the `util-linux` package. This works by cloning the caller, then "unsharing" the shared resources between child and parent, which is initially all resources, and then executing a new function in the child. When called via the `unshare` command from a shell, the function is the entrypoint to another executable program and defaults to `/bin/sh` if not set explicitly.

`unshare` provides flag bits in the system call and analogous parameters on the command line that allow you to select which namespaces to unshare between the parent and the child. Run `man unshare` for a fuller explanation, but the short flags are:

```
-i
	Unshare the IPC namespace

-m
	Unshare the mount namespace

-n
	Unshare the network namespace

-p
	Unshare the PID namespace

-u
	Unshare the UTS namespace

-U
	Unshare the user namespace

-C
	Unshare the cgroup namespace

-T
	Unshare the time namespace
```

Thus, a new process can be launched as a child of the current shell with selected namespaces unshared by running something like:

```sh
unshare [flags] [<command>|/bin/sh]
```
