# Appendix A: Detailed system requirements

We use the key word guidance for requirements wording found in [rfc 2119](https://datatracker.ietf.org/doc/rfc2119/), which is the same wording used in the RFCs themselves.

## Automation

Another motivating principle of the `Samadam` project is that processes that can be automated should be automatable. This means, at minimum:
- System administration tools *must* be scriptable
- Installers *should not* require users to interactively accept a license
- Prompts for user interaction from any CLI tool *must* be skippable
- GUIs for system administration tools *must* be optional front-ends and *must not* be required
- The system *must* be both bootable and runnable without a network connection

