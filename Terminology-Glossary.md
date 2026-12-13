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