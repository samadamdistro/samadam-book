# BSD Jails

`FreeBSD` introduced the `jail` command in its 4.0 release in 2000. Jails expand on the idea of a chroot to provide a virtualized, isolated view of not just the filesystem, but also other system resources, in particular users and the network. A jail gets its own hostname, its own IP address, and is attached to the network either via a virtual bridge device or NAT.[^1] This solves the issue of, for instance, running multiple ftp servers on a single physical host, without needing full OS virtualization.

---

[^1]: A Bridge in computer networking is an appliance that connects multiple local area networks together at the link layer. A virtual bridge is a software application that bridges the physical network card on a computer, if it supports operating in bridged mode, to virtual ethernet devices
attached to processes such as containers and VMs. Network Address Translation, or NAT, provides a way of extending IP address space to account for the fact that the Internet has more attached devices than available IPv4 addresses, by translating many private IPs to a single public IP plus port mappings, allowing devices to share a public IP.
