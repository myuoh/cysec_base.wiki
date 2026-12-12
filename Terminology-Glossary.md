## Design Principles (Saltzer & Schroeder)

- **Least Privilege** — give every subject/process only the access it needs, nothing more.
- **Fail-Safe Defaults** — the default state is closed/deny; access must be explicitly granted.
- **Economy of Mechanism** — keep the design/implementation as simple as possible; complexity breeds vulnerabilities.
- **Complete Mediation** — every access to every object is checked, every time — never cached, never assumed.
- **Open Design** — security should not depend on secrecy of the mechanism, only secrecy of keys/credentials.
- **Psychological Acceptability** — a control nobody can follow is not a control.

## Defense in Depth: Layers

- **Physical** — premises/hardware (locks, rogue devices, wiretapping) — e.g. Networks I physical attacks.
- **Host** — single machine: OS, users, SUID/sudo, kernel boundary — e.g. SUID privilege escalation, patching, `auditd`/`journald`.
- **Network** — traffic between machines: switches, firewalls, protocols — e.g. MAC flooding, ARP poisoning, NAT-not-a-firewall, BGP hijack, TLS inspection, BeyondCorp.
- **Application** — software logic/input handling — e.g. SQLi, XSS, CSRF, IDOR, insecure deserialization, buffer overflow/ret2win, prompt injection.
- **Data** — info itself, at rest/in transit — e.g. encryption, password hashing, key management (Cryptography lecture).
- **Administrative** — people/policy/process — e.g. phishing training, incident response, patch ownership, OSINT/OPSEC.

## 3-2-1 Backup Rule

**3-2-1** — 3 copies of data, on 2 different media types, with 1 copy offsite/offline.

## DNSSEC

**DNSSEC** — adds cryptographic signatures to DNS records to authenticate responses. Not universally deployed, so it does not reliably prevent DNS spoofing in practice.

**Honeypot** - creating an intentionally vulnerable server to attract attackers. Detective control.