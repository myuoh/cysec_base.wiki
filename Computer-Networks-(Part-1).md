# Computer Networks (Part 1)

## 1. Structure and Components

**Network Equipment:**
- **LAN switch** — frames to the addressed port
- **Router** — between networks
- **Home router** — switch + AP + router + NAT + firewall, all in one

---

## 2. Layered Architecture

**How is Data Delivered? — Packet Switching**
- Packets may take any path; the receiver reassembles them

---

## 3. Problems and Their Solutions

### Identity & Addressing
How do we identify a device among billions?
- **LAN:** MAC address (physical, e.g. `00:1A:2B:3C:4D:5E`) — hardcoded on the NIC
- **Internet:** IP address (logical, e.g. `192.168.1.15`) — routable across the Internet
- **Application:** domain names (e.g. `canvas.ru.is`) — readable, mapped to IP addresses by DNS

**Potential Attacks:** spoofing (faking the source address); attacks on the mappings between addresses — **ARP poisoning, DNS cache poisoning**

### Finding the Path
How does a packet know which wire leads to the destination?
- **Layer 2 (LAN):** the switch's MAC table, broadcast, default gateway
- **Layer 3 (Internet):** routers keep routing tables — next hop per destination, built by protocols such as **BGP**

**Potential Attacks:** overloading the switch until it falls back to broadcast; attacking the protocols that build the table, e.g. **BGP hijacking**

### Application Multiplexing
Which application gets the data once it arrives?
- **Ports:** 0–1023 well-known (HTTP 80, SSH 22); higher numbers ephemeral, one per client connection
- **Socket:** IP address + port = one connection

**Attack Surface:** every open port is a potential entry point; **port scanning (e.g. Nmap)** is the reconnaissance step labs start with

### Communication Language: What is a Protocol?
- **Definition:** the rules for format, order and timing of the messages two entities exchange, and the behavior expected of each
- **Components:** syntax, semantics, timing, expected behavior

**Protocol vs. Reality:** vulnerabilities arise when the implementation assumes the other side follows the protocol

---

## 4. Physical + (Data) Link Layer

### Physical Layer
**Functions:** transmitting/receiving bits over a physical medium; synchronization between sender/receiver clocks; encoding & signaling (+5V vs 0V, light pulses, RF waves)

**Security Context:**
- **Wiretapping:** copper radiates, so it can be tapped without cutting the wire
- **Jamming:** denial of service against the medium (common on wireless)
- **Rogue devices:** anything plugged into a wall port is inside the firewall
- **Rule #1:** physical access beats every software control

### Link Layer Functions
- **Framing:** determining the start and end of packets in the bit stream
- **Error detection and correction**
- **Medium access control:** who gets to transmit when? (multiplexing on shared media)
- **Flow control:** don't send faster than the receiver can handle

### Link Layer Protocols
- **Ethernet (802.3):** wired LANs; collision detection (CSMA/CD); in practice point-to-point through switches
- **Wi-Fi (802.11):** shared medium, broadcast to everyone in range; collision avoidance (CSMA/CA)
- **Bluetooth (802.15.1):** master/slave, frequency hopping (FHSS) against interference
- **USB:** host-controlled polling — a device speaks only when the host asks
- **ARP:** maps an IP address to a MAC address on the local link — by asking everyone

### Layer 2 Vulnerabilities

**Wired — ARP Poisoning → MITM:** unsolicited ARP replies ("I am the router/victim"); traffic flows through the attacker, who reads/modifies it.

**Wired — MAC Flooding:** thousands of fake MAC addresses per second; table fills, switch fails open and broadcasts to every port.

**Bluetooth:** each attack is an implementation bug, but the design is why they keep happening:

| Principle | Bluetooth reality |
|---|---|
| Economy of Mechanism | Two stacks (Classic, LE) + dozens of profiles → bigger attack surface |
| Complete Mediation | A pairing outlives the session — one trust decision is permanent |
| Fail-Safe Defaults | Security is negotiated, not required — "Just Works" is a mode, not a bug |
| Least Privilege | Trust is per device, not per capability — a paired speaker can claim to be a keyboard |

To look up: **BlueBorne, BleedingTooth, BIAS, KNOB**

**Rogue Access Points:** listens for client probe requests ("Are you Starbucks-Guest?") and answers. Clients join it, and the attacker can capture packets, spoof DNS, or show a fake captive portal to collect credentials.

**Deauthentication/Jamming:** spoofed "deauth" management frames disconnect clients — for disruption, or to force a reconnect and capture the handshake for offline cracking.

**Physical (BadUSB):** a USB drive masquerading as a keyboard (HID); the OS trusts keystrokes implicitly, allowing instant script execution.

### Defending Layer 2
- **MAC flooding** → port security (cap MAC addresses a port may learn)
- **ARP poisoning** → dynamic ARP inspection, or static ARP entries on key hosts
- **Rogue device on a wall port** → 802.1X (port authenticates the device first)
- **BadUSB** → no software control exists; the port *is* the control — disable it, or trust only your own cables

**Key takeaway:** the controls that matter sit in the switch, not in the endpoint.

## Further Studies (Q&A)
**Q: Choose two or three of the Bluetooth attacks named on the slide and explain which design decision makes each one possible.**

A: KNOB (2019) forces devices to negotiate an encryption key with as little as 1 byte of entropy, then brute forces it, this is a Fail-Safe Defaults failure: the protocol allows negotiating down to a weak key as an accepted default instead of refusing. BIAS (2020) lets an attacker impersonate a device that was already paired, without redoing full authentication, this is a Complete Mediation failure: the old pairing decision is treated as still valid, so it is never re-checked. BlueBorne (2017) chained bugs across multiple Bluetooth  stack implementations and profiles into remote code execution without pairing at all, this is an Economy of Mechanism failure, more stacks and profiles means more code paths, means more bugs to exploit.

**Q: What is the best protection against Bluetooth attacks?**

A: Keep the stack patched, these are implementation bugs, so updates fix them directly. Turn Bluetootn off when not in use (reduces exposure window). Use authenticated pairing (numeric comparison/passkey) instead of "Just Works" mode where the device supports it. Remove old/unused pairings so a stale trust decision can't be exploited later (directly addresses the Complete Mediation issue).

**Q: How do you prevent or defend against Rogue Access Point attacks? Distinguish individuals vs. organizations.**

A: Individuals: disable auto join on open/known networks, use a VPN on any public WiFi, and rely on HTTPS everywhere so content stays unreadable even if traffic is intercepted. Organizations: Deploy WIDS/WIPS (wireless intrusion detection) to detect unauthorized APs broadcasting trusted SSIDs, require WPA2/3-Enterprise (802.1X) rather than open or shared password WiFi, and run periodic physical site surveys to catch rogue hardware.