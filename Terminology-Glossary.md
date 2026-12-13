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