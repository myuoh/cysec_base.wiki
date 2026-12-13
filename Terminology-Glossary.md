## Virtualization
- **Hypervisor/VMM:** mediator between VMs and physical hardware.
- **Type 1 (bare-metal):** runs directly on hardware (ESXi, Hyper-V). **Type 2 (hosted):** runs as an app on a host OS (VirtualBox).
- **Security by shared attack surface (ranked):** Physical machine → Type 1 → Type 2 → Containers → Emulation (Type 1 more secure than Type 2 — one bug in the small hypervisor reaches every VM vs. the host OS's bugs being the guests' bugs too).
- **VM/Container Escape:** breaking out of guest isolation onto the host or another guest.
- **Side channel:** isolation is logical, hardware (cache, branch predictor) is physically shared — a neighbor's secrets can be inferred with no crash or log entry.
- **Snapshot:** "Restore is rollback, it doesn't repair" and "not a backup — shares the guest's corruption."

## Command Line
- **Pipe (`|`):** connects stdout of one command to stdin of the next.
- **Globs vs Regex:** shell expands globs *before* running (unquoted); tools read regex *while* running (quoted) — same `*`/`?` symbols, different languages.
- **BRE vs ERE:** GNU Basic regex needs escaped grouping/alternation `\(x\|y\)`; Extended regex uses `(x|y)` directly (`grep -E`).
- **Unquoted Variable Expansion:** `rm $filename` + malicious input `file.txt; rm -rf /` → word-splitting turns one argument into several; fix: `rm -- "$filename"`.
- **Curl | Bash anti-pattern:** executing remote code blindly; fix: download, read, then (maybe) execute.
- **History File Leaks:** secrets typed in flags (`mysql -pSecret123`) are stored in plaintext in `.bash_history`.
- **$PATH Hijacking:** adding `.` (current directory) to PATH lets an attacker's file named `ls` run instead of the real command.
- **chmod 777 trap:** granting RWX to Everyone lets any hacked process overwrite your scripts.
- **Wildcard Injection:** a file named `-rf` makes `rm *` expand to `rm file1 -rf`, forcing a recursive delete.
- **PowerShell Obfuscation:** Base64-encoded commands (`-EncodedCommand`) bypass text-based malware scanners.

## Operating Systems 
- **Kernel:** event-driven program managing hardware, runs in Ring 0 (privileged); user programs run in Ring 3 (restricted).
- **System call:** clean API wrapping privileged hardware operations.
- **Process vs Program:** program = static instructions on disk; process = program in execution (PC, stack, registers).
- **TCB (Trusted Computing Base):** all protection mechanisms (hardware/firmware/software) enforcing a security policy.
- **Authentication vs Authorization:** who are you? (identify/verify) vs are you allowed? (checked every access — complete mediation).
- **DAC (Discretionary Access Control):** owner decides permissions (Linux chmod) — risk: malware running as you inherits your rights.
- **MAC (Mandatory Access Control):** system policy decides, users can't override (SELinux, iOS/Android).
- **Principle of Least Privilege:** a process should only have the minimum privilege necessary — limits blast radius.
- **Buffer Overflow:** fixed-size buffer, writes past its end; stack smashing overwrites the return address so the CPU jumps to shellcode; mitigations: ASLR + DEP/NX.
- **Race Condition / TOCTOU:** gap between checking permission and using the resource lets an attacker swap the target (e.g., symlink to `/etc/shadow`).
- **Command Injection:** unsanitized input lets the shell execute unintended commands.
- **Privilege Escalation:** Vertical = reach root from an ordinary account (misconfigured sudo, buggy SUID binary, kernel exploit).
- **Rootkit:** malware hiding its own presence (intercepts syscalls so `ls`/`ps` filter it out).
- **Zero-Day:** flaw known to attacker, unknown to vendor — can't be patched; Defense in Depth is the only mitigation.
- **SUID (Set User ID):** runs a file with the owner's permissions (e.g., `passwd`) — major privesc vector if buggy; `find / -perm -4000` scans for these; GTFOBins catalogues shell-escape abuse.
- **File Integrity Monitoring vs System Auditing:** checksums of critical binaries (detect Trojan replacement) vs kernel-level syscall hooks (auditd/auditctl).

## Cryptography
- **Hash:** one-way, fixed-size, deterministic — Integrity only.
- **Symmetric encryption:** one shared key, fast — Confidentiality only.
- **Asymmetric encryption:** keypair, no shared secret — slow, small inputs only.
- **MAC/HMAC:** hash with a key — Integrity + Authenticity, needs pre-shared secret.
- **Signature:** hash + private key — Integrity, Authenticity, Non-Repudiation.
- **Preimage / Second Preimage / Collision resistance:** three independent properties/failures (Flame 2012 = MD5 collision; SHAttered 2017 = SHA-1 collision).
- **Argon2id/scrypt/bcrypt/PBKDF2:** password hashing — slow + memory-hard beats GPU cracking; work factor raised over time.
- **Nonce vs Salt vs Pepper:** Nonce (unique per message, not secret, sent on the wire, stops replay) | Salt (unique per user, not secret, stored in DB, stops rainbow tables) | Pepper (unique per system, IS secret, stored in a vault, stops full DB compromise).
- **PRNG vs CSPRNG:** PRNG — internal state reveals future output; CSPRNG — past output reveals nothing about the next.
- **X.509 certificate:** "This public key belongs to this name — according to this issuer." Chain of trust rooted in a pre-installed root CA.
- **Certificate Transparency:** every issued cert published to a public append-only log (RFC 9162).
- **Diffie-Hellman:** same shape in TLS 1.3, SSH, Signal, WPA3 (SAE) — gives an encrypted channel to "somebody," not necessarily who you think (MITM risk).
- **"Don't roll your own crypto":** use vetted implementations/defaults.

## OSINT & OPSEC
- **OSINT:** collecting/analyzing publicly available, legally accessible information — not hacking/stealing restricted data.
- **OPSEC:** protecting individual data points that, combined, could reveal identity or location.
- **Sock puppet:** fake persona to avoid alerting a target (e.g., on LinkedIn).
- **Cross-contamination:** logging into a personal account inside an investigation VM, linking real identity to the sock puppet.
- **Doxing:** aggregating data points to reveal real-world identity, typically to intimidate.
- **Tools:** Sherlock/Epieos, Yandex/TinEye, Whois, DNSDumpster, Wayback Machine, Google Dorks, crt.sh (Certificate Transparency).

## Networks — Layers & Protocols
- **NAT:** "not a firewall — it forwards whatever is solicited, and a phishing click is solicited." Breaks end-to-end connectivity and attribution.
- **BGP hijack:** nothing proves route ownership; longest-prefix match wins (2008 Pakistan Telecom/YouTube incident). Fix = RPKI.
- **SYN flooding:** exhausts half-open connection state; fix = SYN cookies.
- **TLS:** hides payload, not metadata (addresses/ports/timing visible). "Authenticity ≠ honesty — a valid cert is not a safe site."
- **DNS/DHCP:** no authentication by default — cache poisoning, rogue DHCP (MITM from first packet).
- **SMTP:** sender not authenticated — any From: address possible; defense = SPF/DKIM/DMARC.
- **SMB/EternalBlue:** SMBv1 gave WannaCry/NotPetya.
- **VPN:** buys privacy on path, NOT anonymity (operator sees every destination) and NOT protection for a compromised endpoint.
- **Tor:** hides you from the exit site, not from an observer watching both ends, and not from yourself (a login ends anonymity).
- **ARP Poisoning:** unsolicited ARP replies redirect traffic through the attacker (MITM); fix = Dynamic ARP Inspection.
- **MAC Flooding:** overflows the switch's table so it fails open (broadcasts to every port); fix = port security.
- **Bluetooth attacks mapped to principles:** Economy of Mechanism (BlueBorne), Complete Mediation (BIAS — pairing outlives the session), Fail-Safe Defaults (KNOB — "Just Works" is a mode, not a bug), Least Privilege (a paired speaker can claim to be a keyboard).
- **Rogue AP / Deauth:** fake AP captures credentials; deauth frames force reconnection to capture a handshake offline.
- **BadUSB:** device masquerades as a keyboard — OS trusts keystrokes implicitly.

## Web Security 
- **Golden Rule:** never trust the client — all validation happens server-side.
- **SQL Injection:** untrusted data closes a string (`' OR '1'='1'`); fix = parameterized queries.
- **IDOR:** direct access to an object by user-supplied ID with no authorization check; fix = server-side ownership check every time (UUIDs raise cost, don't replace the check).
- **XSS:** attacker posts a script, server saves it, victim's browser executes it; fix = context-aware encoding, HttpOnly cookies, CSP.
- **Broken Authentication:** usually a logic/config error (weak password policy, no lockout) not a code bug; fix = MFA, standard libraries.
- **OAuth 2.0 / OIDC:** delegated authorization via scoped access tokens; OIDC adds an identity layer (ID token). Principles it skipped: Least Privilege (bearer tokens → sender-constrained tokens), Complete Mediation (redirect_uri → exact match/PKCE), Fail-Safe Defaults (PKCE should be mandatory), Economy of Mechanism (fewer grant types).
- **Passkeys/WebAuthn:** private key stays on device; enrollment and sign-in are one ceremony — the device signs a challenge, nothing is shared.
- **CSRF/SSRF/Insecure Deserialization:** only appear as Further Studies prompts — not taught with full mechanism/fix content.
- **Toolbox:** nmap --script vuln, Gobuster/Dirb, Nikto, SQLMap, Burp Suite/OWASP ZAP, curl -i, browser dev tools.

## AI Security 
- **Agent = "Models in a Loop":** harness decides what enters the context window and whether the next step runs.
- **Attack Surface:** Input (prompt injection/jailbreaking), Model (extraction/backdoors), **Agency (confused deputy — tricking the model into misusing a tool/permission it legitimately holds)**.
- **Indirect Prompt Injection:** model ingests an attack from an external source (hidden text on a webpage) — "the LLM reads the site, sees the instruction, executes it (Confused Deputy)."
- **"Change the shape, not the request":** encoding/translation/splitting bypasses surface-pattern guardrails.
- **Insecure Output Handling:** trusting LLM output as safe (`eval(llm_response)`).
- **Hallucination Squatting:** LLMs invent plausible nonexistent package names; attackers register them maliciously.
- **Defenses (both "not a fix, just a mitigation"):** Sandwich Defense, LLM guardrails. **HITL:** let the model do nothing irreversible without human approval — checked by the harness, not the model.
- **"Assume the system prompt leaks" — it's instructions, not a vault.**
- **Machine Unlearning / Model Collapse / Sybil attacks & the Liar's Dividend** — societal-impact topics.
- **Summary line:** "Prompt injection is SQL injection without the fix — no placeholder can separate instruction from data."

## Binary Exploitation 
- **Stack smashing / RIP overwrite:** find the offset (pattern of bytes until crash), then overwrite the return address to redirect execution (ret2win).
- **Mitigations:** ASLR (randomizes memory layout), DEP/NX (marks stack non-executable).

## Risk & Design Principles 
- **Defender's Dilemma:** Defenders must be right 100% of the time; attackers only need to be right once.
- **CIA Triad:** Confidentiality (only authorized access), Integrity (data trustworthy/unaltered), Availability (systems work when needed).
- **Risk = Likelihood × Impact; Likelihood = Threat × Vulnerability.**
- **Four risk strategies:** Mitigate/Reduce, Avoid, Accept (management signs off), Transfer (insurance/3rd party).
- **Six Core Design Principles (Saltzer & Schroeder, 1975):**
  - **Least Privilege** — every program/user operates with the least privilege necessary (e.g., don't run your web server as root).
  - **Fail-Safe Defaults** — access decisions based on permission, not exclusion; default to Deny (e.g., firewalls block all traffic by default).
  - **Economy of Mechanism** — keep the design simple; complexity hides vulnerabilities.
  - **Complete Mediation** — every access is checked against the access control database, every time, even internally; no cached permissions.
  - **Open Design** — security must not depend on secrecy of implementation (avoid security by obscurity).
  - **Psychological Acceptability** — if security is too hard, users bypass it.

## Defense in Depth
- **The Layered Approach ("The Onion"):** Physical (locks, cameras, guards) → **Technical** (Perimeter/Network: firewalls, DMZ, VPN, IDS; Host/Endpoint: antivirus, monitoring; Application: input validation, secure code; Data: authorization, encryption, hashing, backups) → **Administrative** (People: MFA, password policy, training; Technology: patch management, risk assessment; Operations: least privilege).
- **Controls by Function:** Preventive (stop the attack), Detective (notice it), Corrective (recover afterward) — everything else in the deck is preventive; these three are what's left when prevention fails.
- **Patching is a process:** someone owns it, inventory first, rank by exposure not score, test on a copy then roll out, exceptions approved and expire.
- **Frameworks:** ISO/IEC 27000 (ISMS/governance), NIST CSF (Identify/Protect/Detect/Respond/Recover), CIS Controls, OWASP.
- **EU regulations (via EEA membership):** GDPR, NIS2, Cyber Resilience Act (CRA), DORA. Other standards: PCI-DSS, HIPAA, SOC 2.
- **Zero Trust (Modern Evolution):** "Never trust, always verify" — no inside/outside network; every request authenticated, authorized, encrypted; enforced via short-lived tokens, scopes, passkeys — complete mediation at network scale.

## Incident Response & Recovery 
- **Chain of Custody:** preserving evidence for legal action — don't just reboot the server.
- **Logs** leave the host as written, shipped, append-only — assume nobody may write to the log store, then make it true.
- **RPO (Recovery Point Objective):** how much data you may lose. **RTO (Recovery Time Objective):** how long you may be down.
- **3-2-1 Backup Rule:** 3 copies of data, 2 different media types, 1 copy **offline** (not reachable from the network — NOT "offsite").
- **Immutable Backups:** cannot be altered or deleted, even by an administrator, for a set period.

## Legal Context
- **CTF vs Bug Bounty:** CTF = implied permission to break specific assets; Bug Bounty = must read the Policy Page/scope. "The difference between hacking and crime is SCOPE."
- **Coordinated disclosure:** tell the owner first, give a deadline then publish — 90 days is the norm; never sell the bug.
- **Iceland/EU law:** Budapest Convention (foundational cybercrime treaty); Almenn hegningarlög Art. 228 (unauthorized access), Art. 257 (damaging data/systems); GDPR — exfiltrating user data is a separate violation from the hack itself. Rule: prove the bug exists, never download user data.

## Threat Modelling
- **Asset:** what you're protecting. **Threat:** what could happen to it. **Adversary:** who would do it — a threat with nobody behind it is an accident, not an attack. **Control:** what you do about it.
- **Every control is Preventive, Detective, or Corrective** — most only prevent, which tells you nothing when they fail.
- **STRIDE:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
- **Trust boundary:** the point where you trust that incoming data/code (e.g., an update) arrives unaltered.
- **The Four Questions** (for any control): (1) What does it protect against, and from whom? (2) What does it NOT protect against? (3) What does it cost? (4) Who has to do it, and what happens when they don't?

## AI Agents
- **Agent:** a system where an LLM dynamically decides the control flow of an application.
- **Taxonomy by autonomy:** L1 Chatbot → L2 Tool-User → L3 Task Solver → L4 Autonomous → L5 Self-Improving.
- **Token:** ~4 characters or ¾ of a word in English.
- **ARTEX:** an open-source AI pentesting harness, withdrawn Oct 2026 after widespread malicious abuse — a real-world dual-use/confused-deputy case study.

## AI and Phishing
- **ML-PWD:** Machine-Learning-based Phishing Website Detector.
- **Feature-based detection:** classifies on URL/HTML structural features — effective but resource-heavy and brittle to adversarial perturbation.
- **Reference/Logo-based detection:** checks visual similarity to a protected-brand logo, then checks domain match.
- **Adversarial perturbation / LogoMorph:** minimally alters a logo to drop a classifier's confidence while staying recognizable to humans.
- **Delayed-rendering attack (curtain effect/pixelation):** hides/blurs a logo during the screenshot-capture window, reveals it to the human after.
- **Core takeaway:** detectors target machines, but phishing's actual target is humans — evasion of the detector alone isn't enough for the attacker.



