# Core Principles

Owners of computing devices should *own* their devices. This includes, at some level:
- Understanding how they work *or* being allowed to learn
- Being able to take them apart and put them back together
- Swap out composable parts
- Install and run any legal software for any legal purpose

It doesn't mean you have to be able to build your own circuit boards or learn VHDL and FPGA programming, but you should be able to go to some place like PC Part Picker and assemble a working system from parts. Once complete, this system will have no software other than the BIOS firmware preloaded into the motherboard and whatever other sort of control firmware exists in the other devices. At this point, you should be able to put whatever you want on top of that.

"Whatever you want" may include a complete one-stop solution for general-purpose desktop computing like MacOS or Windows, or a fully-featured popular desktop GNU/Linux distribution like Mint or Manjaro. But if you want to assemble everything yourself to make something fully custom, it should be easier to do that than it presently is. Thus, the goal of `Samadam` is less to be a distribution and more to be a toolchain that allows users to create their own custom and personalized distributions, or even just to add more customization to another distribution than is afforded by its own tooling. `Samadam` will also launch with several usable reference implementations, most of which will be GNU/Linux distributions.

Ensuring that the owner of a device actually owns their device also means:
- Systems should never include DRM [^1]
- No form of malware should ever come pre-installed [^2]
- Software must not be remotely configurable, upgradeable, or uninstallable from the vendor
- Any telemetry used by developers must be opt-in only and must never be required or enabled by default

Note that, as complete general-purpose systems increasingly move to the browser, the principle of opt-in only tracking should include cookies used for any purpose other than synchronizing session state between server and client. These should never be enabled by default, they should never be required, and a prompt to authorize them should always include a prominent, selected-by-default option not to authorize them. Web developers should not use dark patterns to hide the opt-out behind a maze of obscured settings.

Software should always belong to the *user*, not the developer or vendor.

---

[^1]: DRM or "digital rights management," is the utilization of encryption to require keys to unlock software and hardware features. When keys are kept on a hardware module that cannot be read from, this locks usage of software to particular authorized devices and prevents users from being able to do as they please with hardware and software they legally purchased, meaning the vendor, rather than the purchaser, retains ownership. Effectively, purchasers are now renting equipment rather than owning it, and devices may stop working entirely if the vendor goes out of business or simply decides to change a licensing agreement.

[^2]: "Malware" includes adware, spyware, and any form of remote management agent or rootkit not explicitly installed and enabled by the user knowingly and *on purpose*.