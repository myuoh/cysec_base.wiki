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

## OWASP Top 10

* URL: https://owasp.org/Top10/

* Description: The industry-standard, periodically updated list of the most critical web application security risks (e.g. Broken Access Control, Injection, Security Misconfiguration).

* Relevance: Direct industry counterpart to the Web Security lecture's vulnerability list (SQLi, XSS, IDOR, Path Traversal).


## PortSwigger Web Security Academy

* URL: https://portswigger.net/web-security

* Description: A free, continuously updated training platform from the makers of Burp Suite, with written material and live, legally-hackable labs covering nearly every web vulnerability class.

* Relevance: Hands-on practice environment for the exact vulnerability classes taught in the Web Security lecture (SQLi, IDOR, SSRF, deserialization, etc.).

## OSINT & OPSEC

### OSINT Framework

* URL: https://osintframework.com/

* Description: A free, browsable directory tree of open-source intelligence tools and techniques, organized by category (social media, domain/DNS, metadata, dark web, etc.), maintained by Justin Nordine.

* Relevance: A practical companion to the OSINT lecture's DNS-record, metadata, and Certificate Transparency techniques — lets you explore the much larger toolset those techniques belong to.

## Web Security

### OWASP Top 10

* URL: https://owasp.org/Top10/

* Description: The industry-standard, periodically updated list of the most critical web application security risks (e.g. Broken Access Control, Injection, Security Misconfiguration).

* Relevance: Direct industry counterpart to the Web Security lecture's vulnerability list (SQLi, XSS, IDOR, Path Traversal).


### PortSwigger Web Security Academy

* URL: https://portswigger.net/web-security

* Description: A free, continuously updated training platform from the makers of Burp Suite, with written material and live, legally-hackable labs covering nearly every web vulnerability class.

* Relevance: Hands-on practice environment for the exact vulnerability classes taught in the Web Security lecture (SQLi, IDOR, SSRF, deserialization, etc.).

### OWASP Threat Dragon

* URL: https://owasp.org/www-project-threat-dragon/

* Description: A free, open-source threat-modelling tool for drawing data-flow diagrams and systematically listing threats (e.g. via STRIDE) against each element.
* Relevance: A practical tool for applying the Threat Modelling lecture's Asset/Threat/Adversary/Control framework and STRIDE checklist to a real system diagram.

## AI Security, AI Agents & Phishing

### OWASP Top 10 for Large Language Model Applications

* URL: https://genai.owasp.org/llm-top-10/

* Description: The OWASP GenAI Security Project's ranked list of the most critical security risks specific to LLM-based applications (prompt injection, insecure output handling, training data poisoning, etc.).

* Relevance: Directly parallels the AI Security lecture's prompt-injection, jailbreaking, and insecure-output-handling content, with a standardized industry vocabulary.


### MITRE ATLAS

* URL: https://atlas.mitre.org/
* also under Virtualization above

### Verizon Data Breach Investigations Report (DBIR)

* URL: https://www.verizon.com/business/resources/reports/dbir/

* Description: An annual, data-driven analysis of tens of thousands of real-world confirmed data breaches and security incidents, broken down by attack pattern, industry, and actor motivation.

* Relevance: Grounds the Phishing lecture's "most phishing attacks end up in failure" and social-engineering material in large-scale, real incident statistics.


## Anti-Phishing Working Group (APWG) — Phishing Activity Trends Reports

* URL: https://apwg.org/trendsreports/

* Description: Quarterly reports tracking phishing website and phishing-email volumes, targeted brands, and hosting infrastructure trends.

* Relevance: Primary-source data behind the Phishing lecture's discussion of reference-based phishing detection and how quickly phishing sites are taken down once reported.

## Binary Exploitation

### ROP Emporium

* URL: https://ropemporium.com/

* Description: A series of hands-on challenge binaries (across x86, x86_64, ARM, MIPS) specifically designed to teach Return-Oriented Programming techniques, starting with the classic ret2win.

* Relevance: Direct hands-on practice of the Binary Exploitation lecture's stack-smashing/ret2win/ASLR-NX-DEP-bypass material.


### pwn.college

* URL: https://pwn.college/

* Description: A free, university-affiliated (Arizona State University) hands-on platform teaching binary exploitation, reverse engineering, and system security from first principles, with recorded lectures and graded challenges.

* Relevance: A broader, structured practice environment covering the same memory-corruption and exploitation fundamentals taught in the Binary Exploitation lecture.

## Vulnerability Databases

### National Vulnerability Database (NVD)

* URL: https://nvd.nist.gov/

* Description: The U.S. government's repository of standardized vulnerability data (CVEs enriched with CVSS severity scores, CWE weakness types, and affected products).

* Relevance: The authoritative source for looking up any specific CVE referenced across the course (e.g. side-channel/virtualization CVEs, SMBv1/EternalBlue).


### MITRE CVE Program

* URL: https://www.cve.org/

* Description: The canonical, MITRE-maintained list of publicly disclosed cybersecurity vulnerabilities, each assigned a unique CVE identifier.

* Relevance: The original source feeding the NVD and most vulnerability-scanning tools; useful for tracing a CVE back to its original disclosure.


### Exploit Database (Exploit-DB)

* URL: https://www.exploit-db.com/

* Description: An archive of public exploit code and proof-of-concept scripts, maintained by Offensive Security, searchable by CVE, platform, or vulnerability type.

* Relevance: Shows the practical "how it's exploited" side of vulnerabilities discussed in the course (SQLi, buffer overflows, SUID misconfigurations), complementing the Binary Exploitation and Web Security lectures.

