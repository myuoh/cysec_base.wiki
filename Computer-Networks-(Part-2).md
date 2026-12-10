# Computer Networks (Part 2)

## 1. Link Layer

**Node-to-node delivery on the same network**

- **Protocols:** Ethernet, Wi-Fi, Bluetooth, USB, NFC, RFID, ...
- **Address:** MAC (hardware) address

---

## 2. Internet / Network Layer

### What Does the Network Guarantee?

Which of these does IP offer: guaranteed delivery, in-order delivery, delivery within a set time, guaranteed bandwidth, security (no eavesdropping, diversion or undetected modification)?

- **None of them.** IP offers a **best-effort** delivery service

**Network layer functions:** deliver packets to devices anywhere in the network

- **Addressing** — each device is assigned a unique IP address
- **Packetization** — data is divided into manageable packets
- **Routing** — packets are directed from source to destination

**IP datagram:** a header followed by the payload (typically a transport layer "packet")

- IPv4 header fields: version, IHL, type of service, total length, identification, flags, fragment offset, time to live, protocol, header checksum, source address, destination address, options, padding

**How is data delivered? — Packet switching**

- Packets may take any path; the receiver reassembles them

### IPv4 Addresses

- 32 bits, written as four decimal octets (0–255) separated by dots: `10.137.0.18`
- High bits identify the network, low bits the host; the boundary is variable

**CIDR (Classless Inter-Domain Routing)**

- `10.137.0.18/28` — 28 network bits + 4 host bits
- 4 host bits ⇒ 2^4 = 16 addresses = 14 hosts + network + broadcast
- `/31` uses both its addresses, `/32` is just one host
- Netmask `255.255.255.240`, network `10.137.0.16`, broadcast `10.137.0.31`
- So `.18` is not in `10.137.0.0/28`; it sits in `10.137.0.16/28`

**Reserved addresses** (not routable on the Internet)

- **Localhost:** `127.0.0.1` (the entire `127/8` range)
- **Private networks:** `10/8`, `172.16/12`, `192.168/16`, ...
- **Multicast:** `224.` – `239.` (leading bits `1110`)
- **Limited (local) broadcast:** `255.255.255.255/32`

### NAT: One Public Address, Many Hosts

How it works: the router rewrites a private source address and port (`192.168.1.11:51515`) to its public one (`203.0.113.5:50001`), records the pair in the NAT table, and uses it to deliver the reply.

- **What it buys:** many hosts behind one address (IPv4 conservation), and no unsolicited inbound connection — there is no table entry to deliver it to
- **What it costs:** end-to-end connectivity (P2P, VoIP, self-hosted services), attribution (the world sees the gateway, not the device), and state (a reboot clears the table)
- **What opens holes:** UPnP and NAT-PMP let an application ask the router for a forward; under CGNAT you share the address with strangers and cannot forward at all
- **It is not a firewall:** it forwards whatever is solicited, and a phishing click is solicited

### Routing: One Hop at a Time

- A router looks the destination up in a **forwarding table** and sends the packet to the next hop. It never holds the whole path — the next router repeats the lookup
- The table is filled by a **routing protocol** from neighbours' updates (algorithms compute the best path), or by hand as a **static route**. Learning and forwarding are separate jobs
- **Longest prefix match:** with `10.0.0.0/8` and `10.1.1.0/24` both in the table, `10.1.1.7` follows the `/24`, because it is the more specific claim
- **Internet routing:** IGP is used inside an autonomous system, BGP between them

### BGP: Announcements Nobody Verifies

- Between autonomous systems, BGP is a claim — "I can reach this prefix" — and routers believe it
- Which promise wins is policy, not efficiency: peering and transit agreements, price, politics

**Potential Attacks:** **BGP hijack** — nothing proves ownership, so a more specific announcement pulls the traffic (longest prefix match)

- **2008:** Pakistan Telecom announced `208.65.153.0/24`, inside YouTube's `/22`, to block YouTube at home. Its upstream passed it on unchecked, and YouTube was unreachable world-wide for about two hours

**Fix:** RPKI signs who may originate a prefix; only partly deployed

---

## 3. Transport Layer

End-to-end connectivity between processes / programs, identified by **port numbers**.

| TCP | UDP |
|---|---|
| Connection-oriented: three-way handshake (SYN, SYN-ACK, ACK) before any data moves | Connectionless: no handshake, no state kept |
| Delivery guaranteed; flow and congestion control | No guarantees; nothing to set up, which is why it is fast |
| Carries HTTP, SMTP, SSH | Carries DNS, streaming, VoIP |

### Where the Transport Layer Is Attacked

**SYN flooding (TCP)**

- Half-open connections, never completed
- The state table fills; real clients are refused
- **Defence:** SYN cookies

**Source spoofing (UDP)**

- No handshake, so no verification of the sender
- Small query, large answer, aimed elsewhere
- **Defence:** ingress filtering (BCP 38), no open resolvers

**The pattern:** each attack abuses something the protocol needs to do its job.

---

## 4. Application Layer

### The Web: HTTP (port 80)

- Request and response: a method, a status code
- Stateless — cookies carry the state
- URL, headers, cookies, body are all clear text
- Anyone on the path can read it, and rewrite it
- Hidden paths stay accessible even if no link exists

```http
GET /account HTTP/1.1
Host: bank.example
Cookie: session=8f3a2c91d4e7b6a5
```

That cookie is as good as the password ⇒ use **HTTPS** (port 443) = HTTP inside TLS.

### TLS (Transport Layer Security)

- Sits between the application and TCP: wraps HTTP, SMTP, IMAP
- Buys confidentiality, integrity and authentication
- Hides the payload, not the connection: addresses, ports, byte counts and timing stay visible
- Authenticity ≠ honesty: a valid certificate is not a safe site
- **The firewall's blind spot:** a firewall cannot see inside an HTTPS stream, but it can see where it goes

**TLS handshake**

1. **ClientHello:** supported versions and suites, a random value, the server name (SNI), the client's key share
2. **ServerHello:** the chosen suite, a random value, certificate and chain, the server's key share
3. **Secure connection:** both sides hold the same key after one round trip, because the client's share was in its first message (older versions needed two)

### Remote Administration: Telnet vs SSH

- **Telnet (port 23):** obsolete, but common in old routers and IoT devices. Everything is cleartext, passwords included
- **SSH (port 22):** the encrypted replacement, also the basis of `scp` and `sftp`. Run as `ssh user@host`; authenticate with a key pair, not a password

**Potential Attacks:** guessing usernames and passwords — SSH runs on almost every server, and this is the cheapest attack there is

**Hardening SSH**

- **Keys, no passwords:** `PasswordAuthentication no`
- **No root login:** `PermitRootLogin no` — log in as yourself, then escalate deliberately
- **Only the accounts that need it:** `AllowUsers`, disable the rest
- **Slow the guessing:** fail2ban, rate limits, a firewall rule for administering addresses
- **Expose less:** bind to a management network or require a jump host

### DNS (port 53)

- Maps names to addresses: `ru.is` → `76.76.21.21` (as of the lecture)
- A resolver answers from its cache or walks from the root; ask it with `dig ru.is`

**Potential Attacks:** UDP and cleartext by default with no authentication, so whoever answers first is believed — cache poisoning, tunnelling, amplification, typosquatting

### DHCP (ports 67/68)

- Gives a new device its IP address, gateway, DNS servers and netmask

**Potential Attacks:** no authentication — a **rogue DHCP** server answers first and hands the victim its own gateway: Man-in-the-Middle from the first packet

### Email

- **SMTP (sending):** client → server → server; TLS (SMTPS, STARTTLS) covers the wire
- **IMAP and POP3 (retrieval):** log in and pull the mailbox, over TLS in practice; the credential is what gets stolen

**Potential Attacks:** the sender is not authenticated, so any message may carry any `From:` address

**Defence:** SPF, DKIM and DMARC are DNS records saying who may send for a domain, checked by the receiver

**Raw SMTP interaction**

```text
$ telnet mail.server.com 25
HELO attacker
MAIL FROM:<boss@corp.com>
RCPT TO:<victim@corp.com>
DATA
Subject: Fire!
Please help.
.
QUIT
```

### File Sharing

- **FTP (ports 20/21):** nothing is encrypted; control (21) and data (20) are separate channels
- **SMB (port 445):** NTLM authentication can be relayed to another server, and SMBv1 allowed remote code execution — EternalBlue, WannaCry, NotPetya

**Defences:** SFTP (or FTPS) instead of FTP; SMBv1 off, signing required, 445 blocked at the boundary

**SMB with `smbclient`** (a binary protocol with a text-based client)

```bash
smbclient -L //10.0.0.5 -N           # list shares
smbclient //10.0.0.5/C$ -U admin     # connect, then: ls, get xyz
```

---

## 5. Security

### Packet Filtering Firewalls

- **Location:** the network boundary
- **Logic:** compares packet headers against an Access Control List (ACL)
- **Criteria:** source and destination IP and port, protocol, connection state
- **Action:** ALLOW or DROP

| Source | Port | Destination | Action |
|---|---|---|---|
| Any | 443 | web | ALLOW |
| Admin | 22 | web | ALLOW |
| Any | 445 | Any | DENY |
| Any | Any | Any | DENY |

- **Default deny:** the last rule blocks what is not allowed; 445 is named so a later ALLOW cannot quietly re-open it
- **Blind spot:** 443 is allowed for any URL — reading the request takes an application-layer firewall

### VPN (Virtual Private Network)

- An encrypted tunnel to a gateway; past that gateway, you are the gateway
- **Buys:** privacy on the path (hotel Wi-Fi, the ISP) and a different source address
- **Does not buy anonymity:** the operator sees every destination
- Does not fix a compromised laptop
- "No logs" is a vendor claim
- Trust moves; it does not disappear

### Tor

- **Buys:** the site sees the exit, not you
- **Does not buy:** cover from an observer at both ends
- **Does not buy:** cover from yourself — a login ends it

---

## 6. Tools

| Tool | What it does | Example |
|---|---|---|
| `ping` | ICMP echo: is the host up, and latency (RTT) | `ping ru.is` |
| `traceroute` / `tracert` | Maps the path by incrementing TTL; shows where it dies | `traceroute ru.is` |
| `ip addr` (was `ifconfig`) | Addresses, masks, MACs per interface | `ip addr show` |
| `ip route` (was `route`) | Routing table and default gateway | `ip route` |
| `ip neigh` (was `arp`) | ARP cache (neighbour table) | `ip neigh` |
| `ss` (was `netstat`) | Socket statistics, listening ports | `ss -tunlp` |
| `dig` | Detailed DNS lookup: TTL, flags, answer | `dig @1.1.1.1 ru.is` |
| `nslookup` | Simple name resolution | `nslookup ru.is` |
| `tcpdump` | Packet capture, command line | `tcpdump -i eth0 port 80` |
| `wireshark` / `tshark` | Packet capture, GUI / command line | `tshark -Y "http.request.method == POST"` |
| `nmap` | Which hosts answer, which ports are open, what runs there | `nmap -sn 10.137.0.0/28` |
| `curl` | HTTP from the shell | `curl -I https://ru.is` |
| `ftp` | File transfer | `ftp 10.137.0.5` |
| `smbclient` | List shares, fetch files | `smbclient -L //10.137.0.5 -N` |
| `telnet` / `nc` | Talk to services, e.g. SMTP, MQTT | `nc -v 10.137.0.5 1883` |
| `mosquitto_sub` | MQTT subscribe | `mosquitto_sub -h 10.137.0.5 -t '#' -v` |

PowerShell equivalents of the `ip` commands: `Get-NetIPAddress`, `Get-NetRoute`, `Get-NetNeighbor`.

**Default credentials** (`admin:admin`, the password in the manual) are a vulnerability class.

**nmap: three different questions**

- `nmap -sn 10.137.0.0/28` — who is there: no ports, just which of the 14 usable addresses answer
- `nmap -sV 10.137.0.5` — which common ports are open on one host, and what runs on them
- `nmap -sV -p- 10.137.0.5` — every port and what is listening on each


---

## Summary

The old protocols are all plain text on the Internet. Data can be intercepted, modified and redirected, and you can't be sure who is on the other end of the IP address.

---

## Further Studies (Q&A)
**Q: Trusting the inside — UPnP asks the NAT router for a forward and the mapping stays. Why does that make NAT not a firewall? What breaks when you switch UPnP off?**

A: NAT only blocks inbound traffic as a side effect of needing a table entry, it is not a policy decision. UPnP lets any app inside ask the router to create that entry itself, no authentication needed, so the protection disappears the moment something asks for a hole. Turning UPnP off breaks things needing automatic inbound connections: P2P, some VoIP/game consoles, some IoT devices. You would need manual port forwarding instead.

**Q: Inspecting HTTPS — how can a corporate firewall read encrypted traffic, and how could that weaken security?**

A: The company installs its own root CA on every device, then the firewall terminates the real TLS connection and opens a new one to the site itself, structurally the same as a MITM attack, just authorized. The risk: it's one single high-value target, if that proxy or CA key is ever compromised, every employee's "encrypted" traffic is exposed at once.

**Q: Poisoned DNS names — can the attacker read the session? What protects you? Why isn't DNSSEC used everywhere?**

A: Not if HTTPS works correctly, the attacker doesn't hold the real certificate, so the browser blocks the connection with a hard warning instead of quietly continuing. Certificate validation is the actual protection, not DNS. DNSSEC fixes it at the DNS layer directly but isn't universal because it needs correct key management at every zone, and a misconfigured zone becomes unreachable rather than just insecure, while TLS already covers most of the risk anyway.
