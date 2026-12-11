# Threat Modelling

### Terminology

- **Asset** What are you protecting: the money, the account, the file, the service being up.
- **Threat** - what could happen to it
- **Adversary** - who would do it. A threat with nobody behind it is an accident, not an attack.
- **Control** - what you doing about it. Every habit on the hand-out is one.

**Every control does one of three jobs:** it prevents, it notices, or it lets you recover afterwards. Most only prevent - and a control that only prevents tells you nothing when it fails.

### Worked Example: Automatic Updates

- **Protects against:** the bug somebody has already fixed, and whoever is scanning for the version you still run.
- **Does not:** what nobody has fixed yet, software nobody maintains, the machine nobody remembered - or an update that is itself the attack: it crosses a **trust boundary**, and what you trust is somebody else's build arriving unaltered.
- **Costs:** a reboot at the wrong moment, and a change nobody tested - which is why patching is a process, not a switch.
- **Who:** you, once. Then it is the owner's job; the machine with no owner stays unpatched.

