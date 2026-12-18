# Packaging and system configuration

At the core of a Linux *distribution* is the ability to distribute the packages that compose a complete system, which means tooling must be provided that minimally allows a user to:
- Install (and possibly build) packages
- Upgrade packages
- Uninstall packages
- Query a database of installed packages

## Package Management

`Samadam`'s guiding principle of allowing users to install whatever they want means the packaging system needs to be able to define fairly open ways of acquiring and installing software such that the system can keep track of what is installed, where it is installed, and how to upgrade or uninstall it, while doing everything within reason to ensure components work well together and warn you when they are likely not to.

However, you need the ability to break your own system if that's what you want to do. A package manager following these principles must allow you to point at an arbitrary source and provide arbitrary build and install instructions, while still keeping track of what you did so it can be reverted and/or replayed.

## Configuration Management

### Storing System Configuration

There is a fundamental tradeoff at the heart of configuring an operating system between user-friendliness and speed and stability. Linux systems tend to err on the side of user-friendliness, with configuration stored in plain-text, human-readable files that can be edited with any text editor. Windows tends to use much more of a mix, with a lot of configuration stored in .ini files, but much of it in the Windows Registry, a binary database with its own specialized editor. A similar approach is seen in `GNOME`, which stores settings in the `dconf` database, which is a single binary file using a value type called `GVariant` that is part of `Glib`. This database is written to using the `gsettings` tool rather than edited directly in an editor.

Personally, I choose to err on the side of simplicity, sticking with plain-text, human-readable formats everywhere possible.

### Upgrades, Backups, and Rollbacks

Core to a modern operating system are several features that may or may not be found in older operating systems, including utilities to:
- Upgrade the entire system
- Backup the entire system or selected parts of it
- Restore to a previous backup

Furthermore, in some systems such as `openSuSE` and `Guix`, upgrades are *transactional*, in that partial upgrades are not possible, with no changes actually being applied to the running system until all of them are complete.

The process of backing up a system can be implemented in several ways. In principle, if a system can be built from entirely declarative instructions, then only those instructions need to be backed up. However, this cannot possibly include data files. Thus, the process tends to instead involve:
- Stopping IO to the filesystem
- Remounting the filesystem readonly
- Copying all files to a backup volume

Thus, to backup the root filesystem, the system itself would need to be stopped. It is, however, possible to backup a still running system by instead taking a snapshot of the root filesystem, mounting the snapshot readonly, and copying files from the snapshot rather than from the live system. Being able to do this, of course, relies upon being able to take a snapshot. For `btrfs`, the ability to do this is built into the filesystem itself, and it is thus the filesystem used by `openSuSE` in order to enable transactional upgrades. Other Linux filesystems, however, do not support this and instead rely upon `LVM`, which means being able to snapshot a filesystem relies upon that filesystem being installed on a logical volume rather than a raw disk partition.

A fully-customizable, from-scratch distribution cannot dictate the filesystem choices of the user, so instead, we will provide zero-downtime full-system backup and restore capabilities *if* the user chooses to use the technologies that enable this.
