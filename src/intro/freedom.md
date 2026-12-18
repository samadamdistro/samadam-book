# Free software

The Free Software Foundation, which owns the `GNU` project, also issues [guidelines for distributors of GNU/Linux systems](https://www.gnu.org/distros/free-system-distribution-guidelines.html).

## The four essential freedoms

The four essential freedoms that define "free software" can be found [here](https://www.gnu.org/philosophy/free-sw.html). They are:
- The freedom to run the program as you wish, for any purpose (freedom 0).
- The freedom to study how the program works, and change it so it does your computing as you wish (freedom 1). Access to the source code is a precondition for this.
- The freedom to redistribute copies so you can help others (freedom 2).
- The freedom to distribute copies of your modified versions to others (freedom 3). By doing this you can give the whole community a chance to benefit from your changes. Access to the source code is a precondition for this.

## Samadam tooling

The `Samadam` project primarily consists of tooling to create custom Linux distributions, as well as several reference implementations that are GNU/Linux distributions.

We make a commitment to `Samadam` tooling itself always being free software, and it will always be released under a GPL-compatible free license.

## Samadam the distribution

Unfortunately, I cannot and will not make any commitment to following the guidelines of the Free Software Foundation with respect to providing a free software distribution. This is because these guidelines conflict with `Samadam` foundational principles. Specifically:
- Users must be able to install any software they want, from any source
- The packaging system must support recipes and pre-built bundles provided in a fully-decentralized manner

In short, though I intend to provide recipes and packages to start with, there is no such concept in `Samadam` of "official" repos. The official source for any software is the upstream source. The packaging system will support installing from any location whatsoever. If users want to contribute recipes for building and installing non-free software, that is their prerogative as owners of their systems. No attempt will ever be made to scrub community documentation clean of references to and recipes for non-free software.

## Linux and freedom

Additionally, though Linux still considers itself to be free software, the Free Software Foundation does not agree, instead providing a scrubbed `linux-libre` version of Linux with all non-free firmware blobs removed from the source code. If a user wishes to use this kernel instead of the official kernel, or if they want to use any other kernel they can figure out how to use, they can do so, but the reference implementations will use unmodified upstream Linux.

## UEFI and freedom

I cannot find any references in the Free Software Foundation or GNU documentation, but many UEFI bootloaders, in particular the shim bootloader that makes it possible to boot Linux on a system with Secure Boot enabled and a trusted platform module that only holds keys pre-installed by the OEM vendor, consist at least partially of `Tianocore`, which is open source but released under an Intel proprietary license. It seems to me that this means providing assistance to users in using the shim bootloader would mean the Free Software Foundation considers a distro to not be free.

## Practical limits to software freedom

I do not believe the Free Software Foundation would agree with me, but I believe there are at least some good cases to be made for some device controller software and firmware to not be free. Owners of devices should own their devices, but this only means the freedom to do as they please when not infringing upon the rights of others. Modifying the safety control firmware on your car's brake system to make a vehicle that shares the road with other vehicles less safe is not a freedom users should exercise. Radio spectrum is allocated differently from country to country, and in order to enable the creation of wireless-enabled computing devices that can travel and still comply with local regulations, most WiFi cards these days come with reprogrammable transceivers rather than having the channels baked into the EEPROM. This does not mean users should be messing with their WiFi firmware to use unauthorized spectrum and pollute communal airwaves.

## Final thoughts on freedom

This is not an ideological stance, but a practical one. Machine-learning researchers, web developers, graphic designers, video editors, and anyone with a home office often have little choice but to use devices that require non-free drivers and firmware. Only providing systems where this is not possible or not supported prevents those systems from ever gaining widespread adoption. This is admittedly a chicken and egg problem. Device vendors will only start to provide free drivers and firmware if a sufficient quorum of consumers demand it, but consumers will only demand it if their software systems require it, and consumers will not use software systems that require only free drivers and firmware as long as other choices they have are easier to use.

A basic principle of combat I learned as an Army officer is that of the 80% solution, related to the idea that the perfect is the enemy of the good. Battles are not necessarily won because you have a better plan than your enemy. You only need a *good enough* plan that you are ready and able to execute before your enemy is ready and able to respond.

I believe the goals of the Free Software Foundation are laudable and I mostly agree with them, but I do not believe they are achieveable if we demand system integrators and distributors be 100% compliant and pure in never providing any sort of support for the devices owned and used by the vast majority of users. To the credit of the GNU project, its own FAQ states specifically that popularity is not the goal and they would rather promote full freedom even it means no one is using it. I personally disagree with this and believe a world where most users can use mostly free systems is better than a world where a few thousand out of billions of users use completely free systems and everyone else uses primarily proprietary systems.
