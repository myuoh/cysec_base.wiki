# Course Summary

---

## 1. The Method

**Types of Exam Questions**

- Twenty multiple-choice questions: 10 single-answer (1 point each), 10 multi-select (2 points each, marked all-or-nothing)
- Five one-word answers, one point each: a command, a tool, or a term
- Seven written answers, 8–10 marks each, plus one bonus question
- Total: 100 points, plus 10 bonus points that do not count towards the 100

Each written answer is one of three shapes:

- **A vulnerability:** what it is, how it is exploited, what effect the exploit has, and how it is mended
- **A technology:** what it is for, roughly how it works, what security issues it brings with it, and what it does and does not mitigate
- **Defence in Depth and the design principles**, applied to a scenario: name the layer, the control's function, and the principle

One ten-mark bonus question at the end — for the student with time left.

**Four Questions for Any Attack**

Every topic in this course answers the same four things:

- **Surface:** which part of it does the attacker touch?
- **Layer:** where does a control sit — physical, host, network, application, data, or administrative?
- **Function:** does that control prevent, detect, or correct?
- **Principle:** which design principle does it turn on, and what does it cost?

Worked example: an order page that serves any customer's order by its id, to anyone who asks.

**Risk Is Likelihood × Impact**

Risk = Likelihood × Impact
Likelihood = Threat × Vulnerability

- Mitigate, avoid, accept, transfer — four decisions, not one, and accepting is a decision somebody signs
- Budget follows risk, not fear. A thousand default-credential cameras are a high likelihood and a small impact each, until you add them together

---

## 2. The Surface

**Introduction: the Surface Itself**

- **Surface:** everything you expose — mail, USB, ports, the software you run, and the people who run it
- **Layer:** all of them — this deck draws the map others fill
- **Function:** preventive, by narrowing it before anyone arrives
- **Principle:** exposure first — fewer entry points, less to defend

*The mistake to remember: "we are too small to be a target."*

**OSINT: What You Publish**

- **Surface:** what you and your organization publish — profiles, mail headers, documents, job ads, photographs
- **Layer:** administrative and people, with technical by-products
- **Function:** detective for the attacker; preventive for you — that is OPSEC
- **Principle:** least privilege applied to information — publish what the role needs

*The mistake to remember: the profile you forgot, not the one you curated.*

**Virtualization: the Layer Beneath**

- **Surface:** the hypervisor, emulated devices, snapshots, and the CPU caches guests share
- **Layer:** technical, host and hardware
- **Function:** preventive by isolation, detective in the host's own logs, corrective through snapshots
- **Principle:** economy of mechanism — every layer added is another layer to patch

*The mistake to remember: the disk is a file — a snapshot restores the malware with the system.*

---

## 3. The Host and the Network

**Operating Systems: Who Runs as Whom**

- **Surface:** users, permissions, SUID bits, sudo rules, services, and the kernel boundary
- **Layer:** technical, host
- **Function:** preventive (least privilege, patching), detective (auditd, journald, the system log)
- **Principle:** least privilege and complete mediation — every access checked, every process as small as it can be

*The mistake to remember: a SUID bit or a broad sudo rule left in place as a shortcut.*

**Command Line: the Shell as an Execution Path**

- **Surface:** the shell itself — filenames, arguments, `$PATH`, pipes — text that becomes code
- **Layer:** technical, host
- **Function:** preventive (quote, use absolute paths), detective (history, audit)
- **Principle:** fail-safe defaults — an unquoted variable is a guess, and guesses fail open

*The mistake to remember: `curl | bash`, `$PATH` hijacking, and `rm *` in the wrong directory.*

**Networks I: Layers and Links**

- **Surface:** the wire and the local segment — frames, MAC addresses, switches, wireless
- **Layer:** technical, network — the bottom of the stack
- **Function:** preventive by segmentation and port security, detective by watching the segment
- **Principle:** layering as a design principle — each layer has its own trust boundary

*The mistake to remember: trusting the local network — ARP and MAC addresses are unauthenticated.*

**Networks II: Protocols, Ports, Services**

- **Surface:** IP, ports, DNS, TCP and UDP, and whatever is answering on them
- **Layer:** technical, network and perimeter
- **Function:** preventive (default-deny firewall, TLS), detective (IDS, scanning your own estate)
- **Principle:** fail-safe defaults — block, then allow by exception

*The mistake to remember: an exposed management service and a default credential — Lab 7 in one line.*

---

## 4. The Application and the Data

**Web: the Client Controls It**

- **Surface:** everything a browser sends — parameters, headers, cookies, uploaded filenames
- **Layer:** technical, application
- **Function:** preventive (parameterize, authorize every record), detective (access logs, a WAF)
- **Principle:** never trust the client; complete mediation on every request

*The mistake to remember: authorizing on a header the client sets, and serving a record by id without checking whose it is.*

**Binary Exploitation: Control Flow Is Data**

- **Surface:** process memory — the stack, the saved return address, the instruction pointer
- **Layer:** technical, host and application
- **Function:** preventive (bounds checks, safe functions, compiler protections), detective (crash reporting)
- **Principle:** economy of mechanism — C hands you the foot and the gun

*The mistake to remember: the address the program returns to is data an attacker can overwrite — ret2win.*

**Cryptography: What Each Primitive Is For**

- **Surface:** data at rest, data in motion, stored passwords, and the keys protecting all of it
- **Layer:** technical, data
- **Function:** preventive (encryption, signatures), corrective (the slow hash that buys time to reset)
- **Principle:** Kerckhoffs — the mechanism may be public, only the key is secret — the crypto form of open design — and never invent the primitive

*The mistake to remember: a fast hash for passwords, and a key derived from something the attacker already knows.*

---

## 5. People and Models

**Phishing: the Human Layer**

- **Surface:** the person, the link, and the page — a login form that is not yours
- **Layer:** administrative and people, with technical detection on top
- **Function:** preventive (training, passkeys), detective (reporting, ML detectors), corrective (reset the credential)
- **Principle:** psychological acceptability — a control nobody can follow is not a control

*The mistake to remember: "users clicked" is not a root cause.*

**GenAI: Instructions Are Data**

- **Surface:** the model's input channel — prompts, retrieved documents, tool output, training data
- **Layer:** technical, application, plus the training pipeline
- **Function:** preventive (least privilege on tools, treat output as data), detective (trace every tool call)
- **Principle:** complete mediation fails when instructions and data share one channel

*The mistake to remember: passing model output to the next tool as if it were trusted input.*

**AI Agents: a Corpus, a Loop, and a Bill**

- **Surface:** the corpus behind the model, and the loop in front of it
- **Layer:** administrative as much as technical — a supplier, a license, a price
- **Function:** preventive (run no harness you cannot read), detective (the bill — tokens and time expose a loop, and no user can trace an answer)
- **Principle:** an agent is a program whose control flow the model decides; a natural-language front end is a UI, not a mind

*The mistake to remember: running an agent harness from an unvetted fork on a machine you care about.*

---

## 6. The Process

**Defense: Response, Recovery, Availability**

- **Surface:** everything at once, plus the one thing an attacker can take without reading anything — availability
- **Layer:** all three; administrative does the most work
- **Function:** response (detect, then correct), availability (preventive), backups (corrective)
- **Principle:** defense in depth is the principle; risk decides how much of it you buy

*The mistake to remember: spending everything on prevention — the breach is the assumption, not the surprise.*

**Threat Modelling, Worked: Automatic Updates**

*"Turn on automatic updates." — day twelve's exercise, answered.*

- **Protects against:** the bug somebody has already fixed, and whoever scans for the version you still run
- **Does not:** what nobody has fixed, or an update that is itself the attack — a trust boundary, trusting a stranger's build to arrive unaltered
- **Costs:** a reboot at the wrong moment, and a change nobody tested — hence patching is a process, not a switch
- **Who:** you, once; then the owner — and the machine with no owner stays unpatched

**The Same Habit, Classified**

- **Surface:** the update channel — a vendor's build arriving on your machine, along a road nobody here audited
- **Layer:** host, technical — and administrative, because somebody has to own the schedule
- **Function:** preventive, and only preventive — a bug already fixed is closed, and nothing else is touched
- **Principle:** not a design principle but a risk decision — cheap likelihood reduction for a large class of bugs

*So: the first list decides whether to adopt a control; this one says what kind of control it is.*

---

## 7. Across the Layers

**The Same Mistake in Four Layers**

The decision is made from something the attacker controls.

- **Web:** a header that grants staff rights, a record served by id with no owner check
- **Command line:** a `$PATH` entry that runs the attacker's binary instead of `ls`
- **Network:** a rate limit keyed on a forwarded-for header the client sets
- **Model:** a document that says "ignore your instructions," in the same channel as the instructions

*One idea, four decks: never trust the client — complete mediation, on data the client cannot write.*

**Default Deny, Four Ways**

The safe state is closed; opening it is an explicit act.

- **Firewall:** drop everything, then allow by exception
- **Filesystem:** create with no access, then grant per group
- **Input:** allow the shape you expect, not a list of the attacks you remember
- **Tools for a model:** no tool, then the one tool the task needs

*Fail-safe defaults and least privilege, seen from four layers.*

**Detection Is the Layer Nobody Funds**

Every layer has a detective control, and it is the one usually missing.

- **Host:** audit rules and the system log — Lab 4's material
- **Network:** an IDS, and scanning your own estate before someone else does
- **Application:** access logs that record who read which record
- **Response:** logs shipped off the host, append-only, writable by nobody inside
- **Model:** a trace of every tool call, so an injection leaves a trail

*The exam question behind this frame: how would you know?*

---

## 8. The Exam

**A 2025 Paper Question, and Its Answer**

**2025, question 25 (8 marks).** Write a shell command that finds the entries in the system logs under `/var/log` about scheduled commands (cron, crontab) that ran on 9 December that year. Then change it so the lines come out in chronological order.

- **A.** `grep -i "^2025-12-09.*cron" /var/log/*`
- **B.** `cat /var/log/* | grep -i "^2025-12-09.*cron" | sort`

**Why B is not A with a pipe:** `grep` prints the filename at the start of every line, so `grep … /var/log/* | sort` sorts by filename. `cat` first, or `grep -h`, sorts by the timestamp.

**A 2025 Paper Question: What TLS Does Not Stop**

**2025, question 27 (10 marks).** BGP hijacking or ARP poisoning redirects traffic and lets an attacker read, modify, or drop packets. How does TLS mitigate the impact, given that it cannot prevent the redirection? *(Hint: all three ways such an attack can impact security.)*

- **Confidentiality:** encryption hides the content; certificates prove the endpoint is the one named
- **Integrity:** MACs and signatures detect modification, so the connection fails instead of continuing
- **Availability:** TLS cannot prevent a drop — but the failure is visible


