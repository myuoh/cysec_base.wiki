## 1. Economics of Defense

### The Asymmetry of Cyber Warfare

- Defenders must be right 100% of the time.
- Attackers must be right once.

### The CIA Triad

- **Confidentiality:** Only authorized access.
- **Integrity:** Data is trustworthy and unaltered.
- **Availability:** Systems work when needed.

### Security vs. Usability Trade-off

The most secure computer is unplugged, buried in concrete, and guarded by sharks.

**Problem:** It is useless.

**Principle:** Security measures must be *psychologically acceptable*. If security is too hard, users will bypass it.

### Understanding Risk

We do not eliminate risk; we manage it.

- Risk = Likelihood × Impact
- Likelihood = Threat × Vulnerability

**Threat:** Who attacks? A script kiddie, a nation state, or the employee already sitting inside.

**Vulnerability:** Where are we weak? An unpatched bug.

**Cost/impact:** What do we lose? Data, fines, reputation.

### Strategies for Handling Risk

Mitigation is not the only option when facing a risk:

- **Mitigate/Reduce:** Reduce likelihood or impact to an acceptable level.
- **Avoid:** Discontinue the risky activity (e.g., "We will not store credit card numbers").
- **Accept:** The cost of the fix > impact. Management signs off.
- **Transfer:** Move risk to a third party (cyber insurance, cloud provider).

---

## 2. Design Principles and Defense in Depth

### Core Design Principles

- **Least Privilege:** Every program and user should operate using the least amount of privilege necessary to complete the job. Ex. Don't run your web server as root.
- **Fail-Safe Defaults:** Access decisions should be based on permission rather than exclusion. Default to "Deny". Ex. Firewalls should block all traffic by default.
- **Economy of Mechanism:** Keep the design simple; complexity hides vulnerabilities.
- **Complete Mediation:** Every access must be checked against the access control database (even in the internal network). No caching permissions blindly.
- **Open Design:** Security should not depend on the secrecy of the implementation. Avoid security by obscurity.

### The Layered Approach (The Onion)

No single control is infallible. If one layer fails, the next must catch the threat. For example:

- **Physical:** locks, cameras, guards.
- **Technical:**
  - Perimeter/Network: firewalls, DMZ, VPN, intrusion detection
  - Host/Endpoints: antivirus, monitoring
  - Application: input validation, secure code
  - Data: authorization, encryption at rest/in transit, hashing, backups
- **Administrative:**
  - People: MFA, password policies, training
  - Technology: patch management, risk assessment
  - Operations: principle of least privilege

### Controls by Function

Sorts controls by what they do:

- **Preventive:** stop the attack happening (a firewall, a patch).
- **Detective:** notice it happening (an IDS, a log someone reads).
- **Corrective:** recover afterwards (a backup, a restore you have tested).

### Storing Passwords

The question: if the database leaks tonight, what does it cost you?

- **Store:** a slow, salted hash: Argon2id, bcrypt, scrypt.
- **Never:** MD5, SHA-1, bare SHA-256, or anything reversible.
- Salt per user, with a cost factor you can raise.
- Rehash on next login when you raise the cost factor.

### Patching Is a Process

- **Someone owns it.** Every system has a named owner and a schedule; a machine nobody owns does not get patched.
- **Inventory first:** you cannot patch what you have not listed.
- **Rank by exposure, not by score:** already exploited and reachable from outside comes before the rest.
- **Test on a copy, then roll out:** a patch that breaks production is an availability incident.
- **Exceptions** to the schedule are approved and expire, with a name and a date.

---

## 3. Standards, Frameworks, Checklists

### Checklists

- Checklists fossilize procedures
  - Set expected procedure and outcome
  - Can/should be audited
  - Reviewed when mistakes happen and improved
  - Think of them as a synchronisation point
- Allow training and practice
  - Critical when dealing with "real-time" situations
  - When an incident starts, you need to react quickly

### Key Frameworks & Standards

Don't reinvent the wheel. Use established blueprints.

**Management & Process (organization)**

- **ISO/IEC 27000 Series:** International standard for Information Security Management Systems (ISMS). Focus on governance.
- **NIST CSF:** The US standard. Identify, Protect, Detect, Respond, Recover.

**Technical Implementation (developers/ops)**

- **CIS Controls:** Prioritized set of actions (e.g., inventory, data protection, log management).
- **OWASP:** The standard for web application security (e.g., OWASP Top 10).

### EU Regulations

- **GDPR (General Data Protection Regulation):** Stringent rules on privacy, consent, and heavy fines for data breaches.
- **NIS2 Directive:** Mandatory security measures for "Essential Entities" (energy, transport, health, digital infrastructure).
- **Cyber Resilience Act (CRA):** Critical for developers. Mandatory security requirements for products with digital elements (software/IoT) placed on the EU market.
- **Digital Operational Resilience Act (DORA):** IT security/resilience regulation for financial entities and their suppliers.

---

## 4. Incident Response & Recovery

### Response: The Assumption of Breach

Assume you will be (or already are) breached.

- **Incident Response Plan (IRP):** The "fire drill." Who do you call? What do you turn off?
- **Chain of Custody:** Preserving evidence for legal action. Don't just reboot the server!
- Logs leave the host as they are written: shipped, append-only.
- Who may write to the log store? Assume nobody, then make it true.

### Availability and Recovery

Availability is the goal an attacker can take away without reading anything.

- **Taken down by:** floods, resource exhaustion, a dependency failing.
- **Kept up by:** rate limits, spare capacity, redundancy, failover.

When it is down anyway, two numbers decide what you built:

- **Recovery Point Objective (RPO):** How much data may we lose? (How often to back up?)
- **Recovery Time Objective (RTO):** How long may we be down? (How quick to restore?)

### Resilience: The 3-2-1 Backup Rule

- **3** copies of data.
- **2** different media types (e.g., disk + tape/cloud).
- **1** copy offsite, preferably offline (not reachable from the network).

**Immutable backups:** Backups that cannot be altered or deleted, even by an administrator.

---

## 5. CTFs and Bug Bounties

### What is a CTF?

Capture The Flag (CTF) competitions are cybersecurity exercises where participants solve challenges to find a hidden string of text, known as the "Flag".

**The Format:**

- **Jeopardy style:** Challenges are categorized by topic and difficulty. Most common for beginners.
- **Attack-Defense:** Teams defend their own server while attacking others. (Advanced)

### Bug Bounties and Disclosure

The "gig economy" of security: crowdsourced security testing where companies pay independent researchers to find and report vulnerabilities. You find it, you report it, they reproduce it, they pay.

**Platforms:** HackerOne, Bugcrowd, Intigriti, Defend Iceland

**No programme? Coordinated disclosure.**

- Tell the owner first: the vendor, or CERT-IS if you cannot find one.
- Give a deadline, then publish: 90 days is the norm.
- Never sell it. A buyer who wants it kept quiet is the black market.

### CRITICAL: The Rules of Engagement

The difference between hacking and crime is **SCOPE**.

- **In a CTF:** You have implied permission to break specific assets.
- **In bug bounties:** You must read the policy page.
- **Scope constraints**, examples:
  - "Only test `*.dev.example.com`"
  - "Do not perform DDoS"
  - "Do not access user data"

### Legal Context: Europe and Iceland

**International:** The Budapest Convention is the foundational cybercrime treaty. Signed by the US, Iceland and EU members; harmonises "illegal access".

**Iceland (Almenn hegningarlög 19/1940):**

- **Article 228:** Criminalizes unauthorized access to data.
- **Article 257:** Criminalizes damaging data or systems.

**GDPR:** Hacking often involves personal data.

- Exfiltrating a user database is not just hacking; it is a GDPR violation.
- **Rule:** Prove the bug exists, but never download user data.

---

## 6. Modern Evolution: Zero Trust

**Zero Trust:** "Never trust, always verify."

- No "inside" vs. "outside" the network: every request is authenticated, authorised and encrypted.
- Enforced with short-lived tokens with scopes, passkeys instead of passwords, etc.
- Complete mediation at network scale: every access checked, not once at the door.
- **Contrast:** Labs 7 and 8 crossed a perimeter through a jump host with per-student accounts. That is a defensible perimeter, and not Zero Trust.

---

## 8. Summary

- **Mindset:** Defense is difficult; attackers only need one path.
- **Risk:** Drive decisions based on cost vs. benefit.
- **Design:** Least privilege, simplicity, open design.
- **Architecture:** Layered defense (defense in depth).
- **Resilience:** Plan for failure (response & recovery).


## 9. Further Studies (Q&A)
**Q: What makes BeyondCorp trust a device, beyond just the user?**

A: Each managed device gets a certificate tied to a Device Inventory database tracking its real-time state, OS version, patch level, encryption status. Trust isn't "authenticated or not," it's a tier computed from how well the device matches policy, checked per request alongside the user's identity.

**Q: Which design principle does the proxy embody, and which does it violate?**

A: It embodies Complete Mediation, every request is checked against policy, not just once at a VPN gate. It arguably violates Economy of Mechanism, replacing a simple perimeter with an Access Proxy, Device Inventory, and Trust Inferer working together is real added complexity, and complexity hides vulnerabilities.

**Q: What new single point of failure does this create, and how does it affect incident response/recovery?**

A: The central Access Proxy/Trust Inferer becomes the one thing every access decision depends on, compromise or outage there either locks everyone out (availability hit) or grants broad access (security hit), concentrating risk that used to be spread across many perimeter devices. For IR: if that system is what's compromised, responders lose the very tool they'd use to investigate and revoke access.
