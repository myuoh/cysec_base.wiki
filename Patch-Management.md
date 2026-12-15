# Patch Management
Topics covered in Lecture 1

## 1. Attack Surface

The total sum of all potential entry points and exposed assets where an attack vector could be used.

## 2. CVE (Common Vulnerabilities and Exposures)

CVE is a public catalog that gives each known security vulnerability a unique identifier. It is a naming system, not a database of exploit details. Its purpose is to let everyone (vendors, researchers, defenders, tools) refer to the same flaw by the same name.

### What a CVE ID looks like

`CVE-YYYY-NNNNN`, for example `CVE-2021-44228` (Log4Shell).
- **YYYY** is the year the ID was reserved or assigned, not necessarily when the flaw was discovered or fixed.
- **NNNNN** is a sequence number of four or more digits

Each entry has a short description, affected products and versions, and references to advisories, patches, or write-ups.

### Who runs it

- **MITRE** operates the program. It is sponsored by the U.S. government through CISA.
- **CVE Numbering Authorities (CNAs)** assign IDs within their scope. There are hundreds worldwide, including Microsoft, Google, Red Hat, Oracle, Linux kernel maintainers, and some research organizations.
- Anyone can report a vulnerability, usually to the vendor or a CNA, which then reserves and publishes the ID.

### How a CVE is created

1. A vulnerability is discovered by a researcher, vendor, or user.
2. It is reported to the vendor or a CNA, often under coordinated disclosure.
3. The CNA reserves a CVE ID.
4. The vendor develops a fix.
5. The CVE record is published with details, usually alongside the patch.

### CVE vs. related systems


| System     | What it does                                                                   |
| ---------- | ------------------------------------------------------------------------------ |
| CVE        | Identifies the vulnerability                                                   |
| CVSS       | Scores severity from 0 to 10 (Low, Medium, High, Critical)                     |
| CWE        | Classifies the type of weakness, e.g. SQL injection or buffer overflow         |
| NVD (NIST) | Enriches CVEs with CVSS scores, CWE mappings, and affected-product data (CPE). |
| KEV (CISA) | A list of CVEs known to be actively exploited                                  |
| EPSS       | Estimates the probability a CVE will be expoited                               |

### Why it matters

- **Common Language**: scanners, patch tools, SIEMs, and advisories can all cross-reference the same ID.
- **Vulnerability management**: teams match CVEs against their asset inventory to decide what to patch.
- **Compliance and audits**: many frameworks require tracking and remediating from CVEs.
- **Theat intelligence**: attackers' use of specific CVEs can be tracked and shared.

### Limitations

- A CVE tells you a flaw exists, not whether it is exploitable in your environment.
- A high CVSS score doesn't always mean high real-world risk. Exposure, exploit availability, and asset value matter, which is why teams combine CVSS with KEV and EPSS.
- Not every vulnerability gets a CVE, and NVD enrichment has sometimes lagged behind publication.
- Zero-days have no CVE until they are disclosed or patched.

### Practical use

If you are doing defensive work, you can search CVEs at [cve.org](https://cve.org) or [nvd.nist.gov](https://nvd.nist.gov), subscribe to vendor advisories, and prioritize by checking CISA's KEV catalog first. If you're studying for a certification like Security+, expect questions on how CVE, CVSS, and CWE differ.

## 2. Malware Detection

Malware detection is the process of identifying malicious software on a device, in a file, or across network traffic before or during execution. Modern security combines multiple methods to catch both known threats and new variants. 
[Sentinel One - What is malware detection](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fwww.sentinelone.com%2Fcybersecurity-101%2Fthreat-intelligence%2Fwhat-is-malware-detection%2F&ved=0CAEQnM4VahcKEwiI9MKH-p2YAxUAAAAAHQAAAAAQPw&opi=89978449) 
[Cyber Defenders - Malware Detection](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fcyberdefenders.org%2Fcybersecurity-glossary%2Fmalware-detection%2F&ved=0CAYQnM4VahcKEwiI9MKH-p2YAxUAAAAAHQAAAAAQPw&opi=89978449)

### Core Detection Methods

- Signature-based detection: Compares files and hashes against a database of known malware. It is fast and accurate for known threats, but misses new or heavily modified malware.
- Heuristic analysis: Scans Code structure and characteristics for patterns commonly found in malicious programs.
- Behavior-based & AI/ML detection: Monitors how programs act at runtime (such as mass file changes or suspicious process injection) to spot zero-day threats.
- Sandboxing: Runs suspicious files in isolated environment to observe actions safely before allowing them onto the system.

[CrowdStrike - What is Malware Detection](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fwww.crowdstrike.com%2Fen-us%2Fcybersecurity-101%2Fmalware%2Fmalware-detection%2F&ved=0CAEQnM4VahcKEwiI9MKH-p2YAxUAAAAAHQAAAAAQSw&opi=89978449)

## 4. Honeypot

A **honeypot** in cyber security is an isolated decoy system, network, or file designed to look like a real target and lure attackers away from production assets. Because legitimate users have no reason to access a honeypot, any interaction signals suspicious or malicious activity while letting defenders observe attacker tools and techniques.

### How it Works
- Decoy deployment: Security teams set up a fake server, database, application, or file containing fabricated data or realistic vulnerabilities.
- Isolation: The decoy sits in a controlled, monitored environment separate from critical infrastructure so attackers cannot easily pivot into real systems.
- Monitoring and analysis: Logging tools capture IP addresses, commands, exploits, and laware behavior to generate early alerts and threat intelligence.

### Common Types

- Low-interaction: Simulated basic services or login prompts; easy to run and safe, through easier for experienced attackers to spot.
- High-interaction: Runs a full operating system or realistic environment to capture deeper behavior, requiring stricter isolation and maintenance.
- 

[Sophos - What is a Honey Pot in Cybersecurity?](https://www.google.com/url?sa=t&source=web&rct=j&url=https%3A%2F%2Fwww.sophos.com%2Fen-us%2Fcybersecurity-explained%2Fhoneypots&ved=0CAsQnM4VahcKEwig1YS3-52YAxUAAAAAHQAAAAAQPA&opi=89978449)


CVE: Common Vulnerabilities and Exposures

## 5. Attack Vector (Methodology)

A specific path, method, or entry point a threat actor uses to compromise a system, network, or application. Borrowed from biology $-$ where a vector carries a pathogen $-$ it describes how an attacker gets in rather than the damage or payload itself.

### Common Attack Vectors

- **Phishing and social engineering**: Deceptive emails, texts, or calls tricking users into sharing credentials or downloading malware.
- **Compromised or weak credentials**: Stolen, guessed, or reused passwords used for unauthorized logins or credential stuffing.
- **Un-patched vulnerabilities**: Exploiting known software flaws or zero-day bugs before a fix is applied.
- **Mis-configurations**: Improperly set cloud permissions, open ports, or weak firewall rules.
- **Supply chain compromise**: Infiltrating a third-party vendor or software update to reach downstream targets.
- **Malicious attachments or web scripts**: Drive-by downloads, malicious macros, or compromised browser scripts.

### Basic Mitigation

- Enforce multi-factor authentication (MFA) and strong, unique credentials.
- Apply security patches promptly and close unnecessary open ports.
- Train users to spot phishing and suspicious links
- Audit configurations and monitor access to shrink your attack surface

## Further Studies (Q&A)

- **Side channels and shared hardware**
Meltdown breaks user/kernel isolation: speculative execution reads privileged kernel memory before the permission check lands, and the result leaks via a cache-timing side channel. Spectre is broader - it tricks any process into speculatively touching secret data, leaked the same way, and is harder to patch since it abuses speculation itself rather than one bypass. Downfall is newer (2023): a memory optimization feature in Intel chips - the "gather" instruction — leaks data during speculative execution, via a buffer shared across sibling CPU threads, letting one process read another's data (AES keys included) on the same physical core. All three defeat VM isolation the same way: the hypervisor isolates VMs in software, but these leaks happen in shared CPU hardware state underneath that layer. 
[techtarget](https://www.techtarget.com/cybersecurity/news/366547448/Google-unveils-Downfall-attacks-vulnerability-in-Intel-chips?amp=1)
[techrepublic](https://www.techrepublic.com/es/article/intel-downfall-bug/)

 - **Can you trust a container image?**
An image can be poisoned before you ever pull it: a malicious/typosquatted public image, a compromised upstream base image, or a tampered build pipeline. Provenance proves how it was built, not whether the inputs were already bad. Signatures stop tampering after signing, not before. Pinning to a digest locks in whatever you already approved — good or bad. Scanning catches known CVEs/malware signatures, not zero-days or custom backdoors. None of the four catch runtime misconfiguration (excess privileges, mounted host paths) — that's separate hardening (CIS Docker Benchmark territory).


