# Operating Systems

## What is an OS

### The Operating System (Kernel)

- Event-driven program that manages the hardware state
- Acts as a bridge between applications and hardware.
- **The Kernel**
    - The core commands of the OS
    - Runs in **Priviledged Mode (Kernel Mode)**
    - Has direct access to hardware instructions and memory
- **User Space**
    - Where your applications run
    - Runs in **Restricted Mode (User Mode)**

### Abstraction

**Problem:** Raw hardware interfaces (registers, disk controllers) are complex and inconsistent.

**Solution:** System Calls
- The OS wraps hardware instructions in clear software APIs
- API is consistent across platforms, independent of the actual hardware
- When you call `printf()` of `fopen()`, you trigger a **System Call**
- The OS switches to Kernel Mode, performs the hardware task, and returns the result.

### Arbitration / Resource Management

**Problem:** Resources (CPU cycles, RAM, I/O) are finite; multiple programs want them simultaneously

**Solution:** Multiplexing
- **Time Multiplexing**: Scheduling different processes on the CPU over time.
- **Space Multiplexing**: dividing RAM and Disk space among processes and users.
- **Isolation** Ensuring a bug in Process A does not crash or starve Process B


## Key Functionalities

### Process Management (Scheduling)

- **Program vs Process:**
    - **Program:** Static instructions on disk
    - **Process:** A program in execution (loaded into RAM with a specific program counter, stack pointer, and registers).
- **Context Switching:**
    - The OS halts the current process.
    - Saves the CPU register state to a **Process Control Block (PCB)** in RAM.
    - Loads the saved state of the next process.
- **Result:** The illusion of parallelism on a single core.

### Memory Management (Virtual Memory)

- **Address Spaces**: Every process believes it has access to a contiguous map of memory (e.g, `0x00..00` to `0xFF..FF`).
- **Translation:** The OS + Hardware (MMU) map virtual addresses to physical RAM addresses.
- **Protection:**
    - Process A cannot access process B's physical memory pages.
    - A user process cannot access kernel memory
    - **Segfault**: Occurs when a process tries to access an address that has no mapping to a physical address.

### I/O and Interrupt Management

I/O can be millions of times slower than a CPU cycle
We cannot use busy-waiting

1. **Request:** User program requests I/O (System Call).
2. **Sleep:** OS puts the process in a "Waiting" state and yields the CPU to another process.
3. **Interrupt:** When hardware is ready, it sends an electrical signal (Interrupt) to the CPU.
4. **ISR:** CPU jumps to the OS's **Interrupt Service Routine** (essentially a function in the kernel)
5. **Wake:** OS moves the original process back to the "Ready" queue.

### File Systems / Storage Abstraction

- **Physical View:** A hard drive is an array of millions of generic blocks (sectors).
- **Logical View:** The OS creates the concept of Files, Directories, and Paths.
- **Responsibility:**
    - Mapping filenames to physical block addresses
    - Managing metadata (permissions, timestamps)
    - Ensuring consistency (journaling) in case of power loss.

### Protection (Ring 0 vs Ring 3)

Hardware architectures (like x86) support privilege levels.

**Ring 0 (Kernel Mode)**
- Full acess to all hardware instructions.
- Can manipulate memory maps and disable interrupts

**Ring 3 (User Mode)**
- Restricted substet of instructions
- Cannot directly access hardware

**Traps:** If user code attempts a privileged instruction, the CPU hardware "traps" the attempt and hands control to the OS to handle the violation (usually by killing the process).

## Common Operating Systems

### Unix / Linux :crown:

The Unix Philosophy: "everything is a file"

- Hardware, sockets, and data are accessed via **file descriptors**
- Focus on small, modular tools piped together.

- **Linux**: technically the **kernel** (Torvalds, 1991); Monolithic - drivers run in kernel space, so a bad driver is a kernel exploit.
- **Linux Distro**: Kernel + GNU tools + package manager + desktop.
- **macOS: Darwin** (hybrid XNU: Mach + BSD), a certified UNIX

### Windows (compared to Unix)

- **Configuration: The Registry**
    - **Unix**: Uses text files (e.g., `/etc/config`)
    - **Windows**: Uses a centralized hierarchical database (The Registry)
    - Consequence: No path to `grep` and nothing for `auditctl` to watch - the registry has its own query and permission tools.
- **Resource Model:**
    - Resources are treated as abstract **Objects** managed via **Handles**.
    - The access check happens when the handle is created, at `CreateFile` or `OpenProcess` - the same decide-at-open point the kernel makes on Linux.

## Operating Systems and Security

### The OS and the Trusted Computing Base

**Trusted Computing Base (TCP)**
*... all protection mechanisms within a computer system (hardware, firmware, and software) responsible for enforcing a security policy.*

Part of this:
- The OS acts as a gatekeeper between **Subjects** (Users, Processes), and **Objects** (Files and Hardware).
- For protected operations (e.g, `open()`), it checks:
    1. **Authentication**: WHo are you?
    2. **Authorization**: Are you allowed to do this?
- Every access, every time, and nothing cached from the last check: that is **complete mediation**

### Authentication: "Who are you?"

**Identification vs. Verification**
- **Identification:** Claiming an identity (Username)
- **Verification:** Proving it (Password, Biometric, Key).

**Secure Storage (Hashing)**
- **Rule #1:** The OS **never** stores passwords in plain text.
- **Hashing:** The OS stores a cryptographic hash of the password
    - On login: `InputHash = Hash(UserInput)`
    - `if InputHash == StoredHash`, access is granted


### Access Control: "What can you do?"

Once authenticated, the OS uses a **User ID (UID)** to enforce permissions.

- **DAC (Discretionary Access Control):**
    - The **Owner** of the file decides permissions.
    - *Example*: Linux `chmod`. You can make your file readable by everyone.
    - *Risk*: Malware running as "You" can change your file permissions.
- **MAC (Mandatory Access Control):**
    - The **System Policy** decides permissions. Users cannot override this.
    - Used in High Security (SELinux) and Mobile (iOS/Android).
    - *Example:* A web-server process cannot read the `/home` directory, even if run by root.

### The Principle of Least Privilege

<p color="gold">Golden Rule of OS Architecture</p>
A process should only have the **absolute minimum** privileges necessary to do its job.

**Why?**
- It limits the "Blast Radius."
- If a calculator app is hacked, it shouldn't have permission to read the network driver or kernel memory.
- This is enforced via CPU modes (User Mode vs Kernel Mode)

### System Logs - The "Flight Recorder"

- **What**: High-level textual records of events.
- **Content**: (Failed) logins, `sudo` usage, crashes, service output.
- **Locations**:
    - Linux: text files under `var/log/` and the (binary) `systemd` journal.
    - macOS: the "unified log" and some text files in `/var/log`
    - Windows: Event Viewer - one `.evtx` per channel in `%SystemRoot%\System32\winevt\Logs`.
- **Forensics**: The first place admins look after a breach.
- **Evidence, but not tamper-proof**: root can edit or delete files, which is why production ships its logs to another host.

### Reading Logs: Linux journalctl

`less`, `grep`, ... for text files in `/var/log/*`

On a systemd machine the journal is a binary file: use:
`$ journalctl -u ssh --since "1 hour ago" -p err`

- `-u ssh`: one service
- `-p err`: that severity and worse
- `-b`: this boot; (`-b -1` the last)
- `-k`: kernel only
- `-f`: follow live
- `-g`: PATTERN only matching events

Typically need `root` / `adm` privileges to read the logs.

### Reading Logs: macOS Unified Log

Unified log is binary, use:

- `$ log show -- last 1h`: the last hour of events, one per line
- `$ log show --predicate 'process == "sshd"'`: filter inside the logger, not with `grep`
- `--info` / `--debug` are hidden unless you ask
- `$ log stream`: follow live
- `$ log collect`: bundle everything for an incident report

Some logs are still text files, e.g, `/var/log/install.log` and `~/Library/Logs` for applications.

### Reading Logs: Windows Event Log

Windows stores events in binary `.evtx` logs, usually queried with PowerShell or EventViewer.

`Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddHours(-1)}`

- `LogName`: choose a log
- `Level=2`: errors; `1` is critical, `3` is warning
- `-MaxEvents 50`: return at most 50 events
- `wevtutil`: command-line tool to query, export, and manage logs

Event Viewer provides the GUI

### File Integrity & System Auditing

Going deeper than standard logs:

- **System Auditing (Kernel Level):**
    - Hooks into the kernel to track **System Calls**.
    - *Example:* Not just "User logged in," but "Process 402 attempted `open()` on `/etc/shadow` and was denied."
    - Required for strict compliance to various standards (PCI-DSS, HIPAA).
- **File Integrity Monitoring (FIM):**
    - **Threat:** Attackers replacing system binaries (like `/bin/login`) with Trojan horses
    - **Defense** Calculate checksums of critical files and check for changes
    - If the hash of `/bin/login` changes, the OS triggers an alarm immediately


### Enable System Auditing: Windows

A granular policy per event category: log the successes, the failures, or both.

- **GUI**: `secpol.msc`
- **CLI**: `auditpol`

*Read the result in the* **Event Viewer** *, or with `Get-WinEvent` in PS*

### Enable System Auditing: Linux

**Linux Audit Framework** listens for system calls and file changes

Example: Watch for changes to passwords
`$ sudo auditctl -w /etc/shadow -p wa -k pw-change`

- `-w`: Watch this file path
- `-p wa`: Trigger on *w*rite or *a*ttribute change
- `-k`: Tag log entries with a secret key

Log: `/var/log/audit/audit.log`, read with `ausearch` or `aureport`.

### Enable System Auditing: macOS

macOS uses the **Basic Security Module (BMS)**, derived from TrustedBSD; the daemon (auditd) usually runs by default.

- **Configuration**: `/etc/security/audit_control`
- **Reload after a change**: `$ sudo audit -s`
- Logs are binary files
- **Filtering**: `auditreduce`
- **Printing**: `praudit`
- E.g., `auditreduce -d 20261126 -c lo | praudit -l` to show all login attempts (`-c lo`) from a specific date (`-d 20261126`)

## Common Vulnerabilities and Exploits

### Memory Safety: buffer Overflow

stems from C/C++ allowing direct memory manipulation without bounds checking.

- **The Flaw**:
    - A program allocates a fixed buffer.
    - The OS/Program fails to check input size, allowing write *past* the buffer end.
- **The Exploit**:
    - Attacker overflows the stack to overwrite the **Return Address**
    - CPU jumps to laicious code (shellcode) instead of returning to the main function.
- **Mitigation**:
    - **ASLR:** Randomizes memory layout so addresses are hard to guess.
    - **DEP/NX:** Marks stack memory as "Non-Executable."


### Race Conditions

Example: TOCTOU (Time-of-Check to Time-of-Use)

Because OSs multitask, a gap exists between checking the file permissions and using it.

1. **Check:** OS confirms User A can write to `temp.txt`
2. **The Gap (Context Switch):** Attacker quickly swaps `temp.txt` with symbolic link to `/etc/shadow` (password file)
3. **Use:** OS resumes the process and writes to the target, overwriting the password file because the check already passed.

### Command Injection

Occurs when the shell is tricked into executing unintended commands.

- **The Flaw:** Passing unsanitized user input directly to a system command
- **The Exploit:**
    - Script expects a filename: `rm $filename`
    - Attacker inputs: `file.txt; rm -rf /`

### Privilege Escalation

**The attacker's goal:** Getting an identify with wider rights - usually root.

- **Vertical Escalation:** Reach the root from an an ordinary account
    - **A grant that is too broad:** somethingthat runs as root (like `sudo` or `passwd`) is permitted to do more than the administrator meant. No bug is needed.
    - **A program that misbehaves:** it has a bug (e.g., buffer overflow) and the attacker makes it do what it never intended.
- **Kernel Exploits:**
    - Crashing or manipulating the kernel itself
    - **Weak Link:** Third-party **drivers** - full privileges, less rigorous code than the core kernel.

### Rootkits

- Malware that modifies the system to hide its own existence and maintains its presence
- **Goal:** maintain control over a victim's machine (e.g., to use in a botnet)
- **How to hide?** Intercepting system calls, replacing system tools, ...
- Example: When you run `ls` or `ps`, the rootkit filters the output of the underlying system calls to hide the hacker's files and processes.

### Zero-Days Vulnerabilities

- A flaw known to the attacker but unknown to the vendor (0 days to fix)
- **Defense:** "Defense in Depth." You cannot patch it, so you must rely on firewalls, strict access control, procedures, etc to contain it.

Does apply in general, not just for Operating Systems.


## Commands for Sysadmins

### Privileges & Permissions

| Action | Linux Command | PowerShell/Windows |
| :---   | :---          | :---               |
| Execute as root/admin | `sudo [cmd]` | `Start-Process -Verb RunAs` (Or open Terminal as Admin) |
| Change File Permissions | `chmod 755 file` | `icacls file /grant ...` (or `Set-Acl`) |
| View Permissions | `ls -l` | `icacls [file]` (or `Set-Acl`) |
| Change Ownership | `chown user file` | `takeown /f file` (or `Set-Acl`) |
| Change Password  | `passwd` | `Set-LocalUser` |


### File Permissions: Linux vs Windows

#### Linux (POSIX Model)
- Every file is owned by a user and group
- Three Categories: **u**ser, **g**roup, **o**thers
- Three Permission Bits: **r**ead, **w**rite, e**x**ecute
- Written as octal (755) or symbolic (`rwxr-xr-x`)
- ACLs on top: `setfacl` can give any names user/group its own rights - `getfacl` reads them back, and `ls -l` then marks the file with `+`.

#### Windows (ACL Model)
- Uses **Access Control Lists (ACLs)** - there is no simpler mode underneath.
- **Granular**: You can assign distinct permissions to different users / groups.
- **Inheritance**: Files heavily inherit rules from parent folders.
- **The Rights**: Full Control, Modify, Read & Execute, List, Read, Write, ...

### Advanced Permissions: SUID

**SUID** (Set User ID) allows a user to execute a file with the permissions of the **file owner**

Use Case: `passwd`
- **Problem**: Standard users cannot write to the password database (`/etc/shadow`)
- **Solution**: The `passwd` binary is owned by **root** and has SUID set.
- **Result**: When run, the process promotes to root temporarily to save changes

**Set with:** `chmod u+s file`
**Indicator:** `-rwsr-xr-x 1 root root ... /usr/bin/passwd`

#### The Danger
SUID is a major vector for **Privilege Escalation**
- If an SUID root binary has a bug (e.g., buffer overflow), an attacker can exploit it to gain a **Root Shell**.
- Attackers scan for these immediately: `find / -perm -4000`

### Delegation: What May I Run?

```bash
$ sudo -l
User alice may run the following commands on
    workstation:
     (ALL : ALL) ALL
     (root) NOPASSWD: /usr/bin/find
```

- `(ALL : ALL) ALL` means every command as every user:group (but needs a password)
- `(root) NOPASSWD: /usr/bin/find` means run `find` as root with no password needed
- The rule names a **program**, not what you may do with it.

```bash
$ sudo find . -exec /bin/sh \; -quit
# id
uid=0(root) gid=0(root) groups=0(root)
```

- The permitted binary runs as uid 0 and obeys its own arguments, including one that starts a shell - which inherits the identity.
- Anything that runs a command, reads a file or writes a file will do: `vim (!:sh)`, `less (!sh)`, `find -exec`
- [GTFOBins](https://gtfobins.org/) catalogues them

### Process & Service Management

| Action                    | Linux Command           | PowerShell/Windows                              |
| :------------------------ | :---------------------- | :---------------------------------------------- |
| Start/Stop Services       | `systemctl start [svc]` | `Start-Service [svc]` (`Get-`, `Stop-`, `Set-`) |
| List Processes (Snapshot) | `ps aux`                | `Get-Process`                                   |
| Real-Time                 | `top` / `htop`          | `Get-Process \| Sort CPU`                       |
| Kill Process              | `kill -9 [PID]`         | `Stop-Process -Id [PID]`                        |

### Scheduling Jobs with cron

**cron** runs commands on a timetable - a table per user, root's too

- **Yours**: `crontab -e` edits it, `crontab -l` prints it; no user field, so it runs as you
- **The system's:** `/etc/crontab` and `/etc/cron.d/` carry a **user** field; `/etc/cron.daily/` runs every script in it as root.
- **systemd** has its own mechanism: `*.timer` units.
- **Windows**: the Task Scheduler - `schtasks`

**Reading an entry** \
`30 3 * * * root /usr/local/bin/backups.sh` \
*minute, hour, day, month, weekday (\* + every) - 03:30 as* ***root*** *A root job runs root's code - a script others can write is a way in.

## Further Studies (Q&A)
 - A group needs to search /var/log as root, so the administrator grants %students ALL=(root) NOPASSWD: /usr/bin/find
   - What does that give a member beyond the job?
   - What would you grant instead?
   - Does the job need sudo at all?

 - **sudo/SUID scenario**
 - **Granting %students ALL=(root) NOPASSWD:** /usr/bin/find gives more than "search /var/log", find has an -exec flag that runs arbitrary commands as root (find / -exec /bin/bash \;), so this is effectively unrestricted root with no password, no audit prompt. Better: grant read access directly (e.g. group ownership + chmod on /var/log, or a restricted sudo rule like /usr/bin/find /var/log -type f), or decide the job doesn't need sudo at all, a group readable via file permissions needs no privilege escalation.

 - Which mitigation means exist to avoid the problem
of SUID opening the system up for privilege
escalation attacks?

 - **SUID mitigation:** avoid SUID where possible (use capabilities like cap_net_bind_service instead of full root); audit SUID binaries regularly (find / -perm -4000); keep SUID binaries patched since a buffer overflow in one is a root exploit; use mandatory access control (AppArmor/SELinux) to constrain what a SUID binary can do even if compromised.

 - DMA (Direct Memory Access) Attacks: a bus master reads and writes physical memory with the kernel not in the path. Thunderspy (2020) used this over Thunderbolt on an affected laptop, locked and encrypted.
   - How does the attack work?
   - Why do neither accounts, permissions, or encryption stop it?
   - And what does stop it, short of replacing the machine?
   - Run Spycheck on your own laptop: is it affected, and now what?

 - **DMA attacks / Thunderspy**

 - **How it works:** the attacker connects a Thunderbolt-based DMA attack device running PCILeech to the targeted PC, and uses it to load a kernel module that bypasses the Windows login screen, a bad actor unscrews the backplate to reprogram the Thunderbolt controller's firmware directly. 
[securityweek](https://www.securityweek.com/thunderspy-more-thunderbolt-flaws-expose-millions-computers-attacks)
[kensington](https://www.kensington.com/en-nz/news-index-blogs-press-center/docking-connectivity-blog/understanding-the-thunderspy-exploit-how-to-protect-your-thunderbolt-port/)

 - **Why accounts/permissions/encryption don't stop it:** DMA lets the attached device read/write physical memory directly, bypassing the CPU and OS entirely, it works even if you follow best security practices, lock or suspend the computer, use Secure Boot, and strong account passwords, because none of those controls sit in the DMA path.  [darkreading](https://www.darkreading.com/endpoint/thunderbolt-vulnerabilities-could-threaten-millions-of-pcs)

 - **What does stop it:** Kernel DMA protection relies on the IOMMU to block external peripherals from starting and performing DMA unless an authorized user is signed in and the screen is unlocked, but it's only available on a limited number of systems shipping since 2019; all systems released 2011–2019, and newer ones without it, remain fully vulnerable forever. Short of a newer machine with this hardware feature, there's no software fix. 
[microsoft](https://www.microsoft.com/en-us/security/blog/?p=91094)
[thunderspy](https://thunderspy.io/ts2.html)

 - **Spycheck**: run it from thunderspy.io against your own laptop to see if it's affected, if it is, the only real mitigations are enabling Kernel DMA Protection (if supported) and never leaving the machine unattended with physical access to the port.