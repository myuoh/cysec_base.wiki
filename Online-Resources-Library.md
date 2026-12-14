## Risk, Security Principles & Frameworks

### NIST Cybersecurity Framework (CSF) 2.0

* URL: https://www.nist.gov/cyberframework

* Description: The US National Institute of Standards and Technology's framework for managing and reducing cybersecurity risk, organized around six functions (Govern, Identify, Protect, Detect, Respond, Recover).

* Relevance: Directly supports the Intro lecture's risk (Likelihood × Impact) and risk-decision (mitigate/avoid/accept/transfer) concepts with an industry-standard structure for the same ideas.

### NIST Special Publication 800-63B-4 — Digital Identity Guidelines: Authentication and Authenticator Management

* URL: https://csrc.nist.gov/pubs/sp/800/63/b/4/final

* Description: Official US federal guidance on authenticator (password, MFA, passkey) security requirements and best practices.

* Relevance: Backs up the course's password-hashing (salt/pepper/slow-hash) and passkey/MFA material with the authoritative government standard.

## Virtualization & Containers

### CIS Docker Benchmark

* URL: https://www.cisecurity.org/benchmark/docker

* Description: Community-consensus secure configuration guidelines for Docker hosts, daemons, and container images.

* Relevance: Concrete, practical companion to the Virtualization lecture's "secure image/template management" and "hypervisor/host hardening" mitigations.

### MITRE ATLAS (Adversarial Threat Landscape for AI Systems)

* URL: https://atlas.mitre.org/

* Description: A living knowledge base of real-world adversary tactics and techniques specifically targeting AI/ML systems, modeled on MITRE ATT&CK.

* Relevance: Extends the AI Security lecture's prompt-injection/jailbreaking material into a structured, continuously-updated threat catalogue.

## Command Line & Operating Systems

### GTFOBins

* URL: https://gtfobins.github.io/

* Description: A curated, searchable catalogue of standard Unix binaries that can be abused to bypass local security restrictions (e.g. escape a restricted shell, escalate privileges via SUID/sudo misconfiguration).

* Relevance: Directly extends the OS lecture's SUID privilege-escalation and sudo -l material — shows exactly which "everyday" binaries turn an overlooked permission into a root shell.

### MITRE ATT&CK

* URL: https://attack.mitre.org/

* Description: A globally-used knowledge base of adversary tactics and techniques observed in real-world intrusions, organized by attack-lifecycle stage.

* Relevance: Gives a structured vocabulary (reconnaissance, execution, privilege escalation, lateral movement, exfiltration) that maps onto almost every attack discussed across the course.

## Cryptography

### NIST SP 800-63B-4 — Digital Identity Guidelines

* URL: https://csrc.nist.gov/pubs/sp/800/63/b/4/final

* Same as in Risk, Security and Frameworks chapter


## OWASP Cheat Sheet Series — authentication & cryptographic storage

* URL: https://cheatsheetseries.owasp.org/

* Description: Concise, practitioner-focused "cheat sheets" on specific security topics (password storage, cryptographic storage, session management, etc.), maintained by OWASP.

* Relevance: Practical, example-driven supplement to the Cryptography lecture's salt/pepper/nonce and MAC-vs-signature material.

## OSINT & OPSEC

### OSINT Framework

* URL: https://osintframework.com/

* Description: A free, browsable directory tree of open-source intelligence tools and techniques, organized by category (social media, domain/DNS, metadata, dark web, etc.), maintained by Justin Nordine.

* Relevance: A practical companion to the OSINT lecture's DNS-record, metadata, and Certificate Transparency techniques — lets you explore the much larger toolset those techniques belong to.

### Web Security

##OWASP Top 10

* URL: https://owasp.org/Top10/

* Description: The industry-standard, periodically updated list of the most critical web application security risks (e.g. Broken Access Control, Injection, Security Misconfiguration).

* Relevance: Direct industry counterpart to the Web Security lecture's vulnerability list (SQLi, XSS, IDOR, Path Traversal).


## PortSwigger Web Security Academy

* URL: https://portswigger.net/web-security

* Description: A free, continuously updated training platform from the makers of Burp Suite, with written material and live, legally-hackable labs covering nearly every web vulnerability class.

* Relevance: Hands-on practice environment for the exact vulnerability classes taught in the Web Security lecture (SQLi, IDOR, SSRF, deserialization, etc.).

