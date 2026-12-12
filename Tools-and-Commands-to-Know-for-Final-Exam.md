# Tools and Commands
 
Each entry has a **Use** line (what it is for), the **common options**, and a typical **pattern** (the way it is normally used to solve a problem).
 
---
 
## 1. Tools
 
### nmap
**Use:** Scan hosts/ports, detect services and versions (recon).
 
- `-sn`: host discovery only (ping scan, no port scan)
- `-Pn`: skip host discovery, treat host as up (useful when ICMP is blocked)
- `-p 80,443` / `-p 1-1000` / `-p-`: choose ports (`-p-` = all 65535)
- `-sS`: TCP SYN ("stealth") scan (needs root)
- `-sT`: TCP connect scan (no root needed)
- `-sU`: UDP scan (slow)
- `-sV`: detect service versions
- `-sC`: run default NSE scripts
- `-O`: OS detection
- `-A`: aggressive (`-sV -sC -O` + traceroute)
- `--script <name>`: run a specific NSE script (e.g. `--script vuln`)
- `-T0` to `-T5`: timing template (`-T4` is common)
- `-oN <file>` / `-oX <file>` / `-oA <base>`: save output (normal / XML / all formats)
 
```bash
nmap -sn 192.168.1.0/24                  # 1. find live hosts
nmap -p- -T4 10.10.10.5                  # 2. find all open ports
nmap -sV -sC -p 22,80,445 10.10.10.5     # 3. enumerate the open ports
```
 
### curl
**Use:** Send HTTP(S) requests from the command line (test endpoints, inspect headers, download files).
 
- `-i`: include response headers in output
- `-I`: HEAD request (headers only)
- `-v`: verbose (shows request and response)
- `-s`: silent (no progress bar); `-S` shows errors anyway
- `-X <METHOD>`: set method (`POST`, `PUT`, `DELETE`)
- `-d '<data>'`: send data in the body (implies POST)
- `-H '<Header: value>'`: add a header
- `-o <file>` / `-O`: save output to a file / use the remote filename
- `-L`: follow redirects
- `-k`: ignore TLS certificate errors
- `-u user:pass`: basic authentication
- `-b` / `-c <file>`: send / save cookies
- `-A '<agent>'`: set User-Agent
- `-F 'file=@path'`: multipart file upload
 
```bash
curl -i http://target/                                   # look at headers
curl -X POST -d 'user=admin&pass=test' http://target/login
curl -H 'Content-Type: application/json' -d '{"a":1}' http://target/api
curl -L -o page.html http://target/redirect
```
 
### smbclient
**Use:** Connect to and list SMB/Windows file shares.
 
- `-L //<host>`: list shares on a host
- `-N`: no password (anonymous / null session)
- `-U <user>`: connect as a user (`user%password` to pass the password inline)
- `//<host>/<share>`: connect to a share
- `-c '<cmds>'`: run commands non-interactively
- Inside the prompt: `ls`, `cd`, `get <file>`, `put <file>`, `mget *`, `recurse ON`, `prompt OFF`
 
```bash
smbclient -L //10.10.10.5 -N             # 1. list shares anonymously
smbclient //10.10.10.5/public -N         # 2. connect to a share
smb: \> get secret.txt                   # 3. download files
```
 
### gobuster
**Use:** Brute-force web directories/files, DNS subdomains and virtual hosts from a wordlist.
 
- Modes: `dir` (directories/files), `dns` (subdomains), `vhost` (virtual hosts)
- `-u <url>`: target URL (`dir`, `vhost`)
- `-w <wordlist>`: wordlist
- `-x php,html,txt`: file extensions to try
- `-t <n>`: threads
- `-s <codes>` / `-b <codes>`: whitelist / blacklist status codes
- `-k`: skip TLS verification
- `-o <file>`: save output
- `-d <domain>`: target domain (`dns` mode)
 
```bash
gobuster dir -u http://target -w /usr/share/wordlists/dirb/common.txt -x php,txt
gobuster dns -d example.com -w subdomains.txt
```
 
### dirb
**Use:** Simple web content/directory brute-forcer (older, simpler alternative to gobuster).
 
- Syntax: `dirb <url> [wordlist] [options]`
- `-X .php,.txt`: extensions to append
- `-o <file>`: save output
- `-r`: non-recursive
- `-N <code>`: ignore responses with this status code
- `-a '<agent>'`: custom User-Agent
- `-u user:pass`: authentication
- `-S`: silent mode
 
```bash
dirb http://target /usr/share/wordlists/dirb/common.txt -X .php,.bak
```
 
### exiftool
**Use:** Read/edit file metadata (EXIF, author, GPS, software, timestamps), useful in OSINT and forensics.
 
- `<file>`: print all metadata
- `-a`: show duplicate tags
- `-u`: show unknown tags
- `-g1`: group output by category
- `-gps:all`: show only GPS tags
- `-<TAG>`: show one tag (e.g. `-Author`)
- `-<TAG>=<value>`: write a tag
- `-all=`: strip all metadata
- `-overwrite_original`: do not keep `_original` backup files
- `-r`: recurse into directories
- `-csv`: output as CSV
 
```bash
exiftool photo.jpg                        # read everything
exiftool -gps:all photo.jpg               # where was it taken?
exiftool -Author="Alice" doc.pdf          # edit
exiftool -all= -overwrite_original img.jpg  # scrub metadata
```
 
### find
**Use:** Search the filesystem for files by name, type, time, size or permissions.
 
- `-name '<pat>'` / `-iname`: match name (case-sensitive / insensitive)
- `-type f|d|l`: file / directory / symlink
- `-size +10M`: size filter (`k`, `M`, `G`)
- `-mtime -7`: modified in the last 7 days; `-mmin -30`: last 30 minutes
- `-user <u>` / `-group <g>`: owner / group
- `-perm 644` (exact), `-perm -4000` (at least these bits), `-perm /u+s`
- `-maxdepth <n>`: limit recursion depth
- `-exec <cmd> {} \;`: run a command on every match
- `2>/dev/null`: hide "Permission denied" noise
 
```bash
find . -name "index.html" -type f
find / -perm -4000 -type f 2>/dev/null        # SUID binaries (privesc recon)
find /var/log -mtime -1 -name "*.log"
find . -type f -name "*.txt" -exec grep -l "password" {} \;
```
 
### grep
**Use:** Search text for a pattern.
 
- `-i`: ignore case
- `-r` / `-R`: recursive
- `-n`: show line numbers
- `-v`: invert (lines that do NOT match)
- `-c`: count matching lines
- `-l`: list only filenames that match
- `-o`: print only the matched part
- `-w`: match whole words
- `-E`: extended regex (like `egrep`)
- `-F`: fixed string (no regex)
- `-A n` / `-B n` / `-C n`: n lines of context after / before / around
 
```bash
grep -rin "password" /etc/ 2>/dev/null
grep -E "^(ERROR|WARN)" app.log
grep -C 3 "Failed password" /var/log/auth.log
```
 
### journalctl
**Use:** Read systemd logs (Linux).
 
- `-u <unit>`: logs for one service (e.g. `-u ssh`)
- `-b`: current boot (`-b -1` = previous boot)
- `-f`: follow live
- `-n <N>`: last N lines
- `-p err`: filter by priority (`emerg`..`debug`)
- `--since "1 hour ago"` / `--until`: time range
- `-k`: kernel messages only
- `-r`: newest first
- `-o json|short-iso|cat`: output format
 
```bash
journalctl -u ssh --since "today" -p warning
journalctl -b -p err
journalctl -f -u nginx
```
 
### log show
**Use:** Read macOS unified logs.
 
- `--last <t>`: recent window (e.g. `1h`, `30m`)
- `--start "<date>"` / `--end "<date>"`: time range
- `--predicate '<expr>'`: filter (`process == "sshd"`, `eventMessage CONTAINS "fail"`)
- `--info` / `--debug`: include lower-level messages
- `--style syslog|json|compact`: output format
- `--archive <file>`: read from a `.logarchive`
 
```bash
log show --last 1h --predicate 'process == "sshd"'
log show --last 1d --predicate 'eventMessage CONTAINS "authentication"' --info
```
 
### Get-WinEvent
**Use:** Read Windows event logs (PowerShell).
 
- `-LogName <name>`: `Security`, `System`, `Application`
- `-MaxEvents <n>`: limit results
- `-FilterHashtable @{...}`: fast filter (`LogName`, `Id`, `Level`, `StartTime`, `EndTime`)
- `-FilterXPath '<xpath>'`: XPath filter
- `-Path <file.evtx>`: read an exported log file
- `-ListLog *`: list available logs
- Pipe to `Where-Object`, `Select-Object`, `Format-List -Property *`
 
```powershell
Get-WinEvent -LogName Security -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} | Select TimeCreated, Message   # failed logons
Get-WinEvent -Path .\capture.evtx -MaxEvents 50
```
 
### dmesg
**Use:** Show the kernel ring buffer: boot, driver and hardware messages.
 
- `-T`: human-readable timestamps
- `-H`: human-friendly output (pager + colors)
- `-w`: follow new messages
- `-l err,warn` / `--level=err,warn`: filter by level
- `-k`: kernel messages only
- `-c`: clear the buffer after printing (root)
 
```bash
dmesg -T | tail -n 50
dmesg --level=err,warn
sudo dmesg -w                    # watch while plugging in a USB device
```
 
### sha256sum
**Use:** Generate and verify SHA-256 (256-bit) checksums to confirm that a file has not been corrupted or altered.
 
- `<file>`: print the hash
- `-c <file>` / `--check`: verify hashes listed in a checksum file
- `-b` / `-t`: binary / text mode
- `--status`: no output, exit code only
- `-w`: warn about improperly formatted lines
 
```bash
sha256sum file.iso                       # generate
sha256sum file.iso > file.iso.sha256     # save
sha256sum -c file.iso.sha256             # verify (prints "file.iso: OK")
echo "<expected_hash>  file.iso" | sha256sum -c -
```
 
### sudo -l
**Use:** Show what the current user may run with sudo; look for binaries runnable as root (often with no password, `NOPASSWD`), a first step in privilege escalation.
 
- `-l`: list allowed (and forbidden) commands
- `-ll`: longer format
- `-U <user>`: list for another user (needs privileges)
- `-u <user> <cmd>`: run a command as another user
 
```bash
sudo -l
# (root) NOPASSWD: /usr/bin/vim   -> check GTFOBins for how to abuse it
```
 
### chmod
**Use:** Change file permissions.
 
- Octal: `r=4`, `w=2`, `x=1`, summed per **u**ser / **g**roup / **o**ther (e.g. `755` = `rwxr-xr-x`, `644` = `rw-r--r--`, `600` = `rw-------`)
- Symbolic: `[ugoa][+-=][rwx]`, e.g. `u+x`, `g-w`, `o=r`, `a+r`
- `chmod +x <file>`: adds execute permission (for all classes, subject to umask); use `u+x` for the owner only
- `-R`: recursive
- `-c`: report changes
- Special bits: `4xxx` = SUID, `2xxx` = SGID, `1xxx` = sticky
 
```bash
chmod 755 script.sh
chmod +x script.sh
chmod u+x,go-w script.sh
chmod 600 ~/.ssh/id_rsa      # required for SSH private keys
```
 
### strings
**Use:** Print sequences of printable characters in binary files (find hardcoded passwords, URLs, flags, function names).
 
- `-n <len>`: minimum string length (default 4)
- `-a`: scan the whole file
- `-t x` / `-t d`: show offset in hex / decimal
- `-e l|b`: 16-bit little/big-endian (UTF-16, common in Windows binaries)
- `-f`: print the filename before each string
 
```bash
strings -n 8 binary | less
strings -a binary | grep -i "flag\|password"
strings -e l windows.exe | head
```
 
### objdump
**Use:** Display information from object files (disassemble code, view sections and symbols).
 
- `-d`: disassemble executable sections
- `-D`: disassemble everything
- `-M intel`: Intel syntax instead of AT&T
- `-s`: dump the raw contents of sections
- `-j <section>`: limit to one section (e.g. `-j .text`)
- `-h`: section headers
- `-t`: symbol table
- `-R`: dynamic relocations (shows GOT/PLT entries)
- `-x`: all headers
 
```bash
objdump -d -M intel ./vuln | less
objdump -d -M intel ./vuln | grep -A 20 "<main>:"
objdump -R ./vuln
```
 
### checksec
**Use:** Report a binary's exploit mitigations (RELRO, stack canary, NX, PIE, ASLR/FORTIFY) to decide which exploitation technique is possible.
 
- `--file=<bin>`: check a binary (checksec.sh)
- `--dir=<dir>`: check all files in a directory
- `--proc=<name>`: check a running process
- `--format=json|csv`: machine-readable output
- With pwntools: `checksec <bin>`
 
How to read it:
- **NX enabled**: stack not executable, so shellcode on the stack won't run (use ROP/ret2libc)
- **Canary found**: stack smash is detected (need a leak or bypass)
- **PIE enabled**: binary base is randomized (need an address leak)
- **No PIE / No canary / NX disabled**: easiest cases
 
```bash
checksec --file=./vuln
```
 
### ROPgadget
**Use:** Find ROP gadgets (short instruction sequences ending in `ret`) in a binary to chain together when NX prevents running injected code.
 
- `--binary <file>`: target binary
- `--only "pop|ret"`: only gadgets made of these instructions
- `--filter "<regex>"` / `--badbytes "00|0a"`: exclude gadgets
- `--string "/bin/sh"`: search for a string in the binary
- `--opcode <hex>`: search for an opcode
- `--ropchain`: try to build a chain automatically
- `--depth <n>`: max gadget length
- `--range <start-end>`: restrict the address range
 
```bash
ROPgadget --binary ./vuln --only "pop|ret"
ROPgadget --binary ./vuln --string "/bin/sh"
ROPgadget --binary ./vuln | grep "pop rdi"
```
 
### gdb
**Use:** GNU debugger: step through a program, inspect registers/memory, find crash offsets.
 
- `gdb -q <bin>`: start quietly
- `gdb --args <bin> <arg1>`: pass arguments
- `-x <file>`: run commands from a file; `--batch`: non-interactive
- Inside gdb:
  - `break <func|*addr>` / `b`: set breakpoint; `info breakpoints`
  - `run [args]` / `r`: start; `continue` / `c`: resume
  - `next` / `n`, `step` / `s`: step over / into a source line
  - `nexti` / `ni`, `stepi` / `si`: step one instruction
  - `bt`: backtrace
  - `info registers` / `i r`: registers
  - `x/20x $sp`: examine memory (`x/s` string, `x/i` instruction, `x/gx` 8-byte hex)
  - `disassemble <func>` / `disas`: disassemble
  - `print <expr>` / `p`: evaluate (`p $rsp`, `p/x var`)
  - `set disassembly-flavor intel`
  - `finish`, `quit`
- Plugins `pwndbg` / `gef` add nicer views and pattern tools
 
```bash
gdb -q ./vuln
(gdb) break main
(gdb) run
(gdb) x/20x $sp
(gdb) info registers
```
 
### qemu-img
**Use:** Create, inspect and convert virtual disk images (e.g. convert a VM disk to `raw` so forensic tools can read it).
 
- `info <img>`: format, virtual size, disk size
- `create -f qcow2 <img> 10G`: create a new image
- `convert -f <src_fmt> -O <dst_fmt> <in> <out>`: convert between `raw`, `qcow2`, `vmdk`, `vdi`, `vhd`
- `-p`: show progress
- `resize <img> +5G`: grow/shrink
- `check <img>`: check for corruption
- `snapshot -l <img>`: list snapshots
 
```bash
qemu-img info disk.qcow2
qemu-img convert -p -f qcow2 -O raw disk.qcow2 disk.raw
```
 
### volatility
**Use:** Memory forensics: analyze RAM dumps for processes, network connections, injected code and credentials.
 
**Volatility 3** (`vol`, `vol.py`, or `python3 vol.py`):
 
- `-f <dump>`: memory image
- `-o <dir>`: output directory for dumped files
- `-r csv|json`: output renderer
- `windows.info`: OS/kernel info
- `windows.pslist` / `windows.pstree` / `windows.psscan`: processes (psscan finds hidden ones)
- `windows.cmdline`: process command lines
- `windows.netscan`: network connections
- `windows.malfind`: possible injected code
- `windows.filescan`, `windows.dumpfiles --virtaddr <addr>`: find / extract files
- `windows.hashdump`: password hashes
- `linux.pslist.PsList`, `linux.bash.Bash`: Linux equivalents
 
**Volatility 2:** `volatility -f <dump> imageinfo`, then `--profile=<profile> pslist|netscan|cmdline|malfind`.
 
```bash
vol -f mem.raw windows.info
vol -f mem.raw windows.pslist
vol -f mem.raw windows.netscan
vol -f mem.raw -o ./out windows.dumpfiles --virtaddr 0xfa8000123456
```
 
### nc (netcat)
**Use:** Open arbitrary TCP/UDP connections or listen on a port: banner grabbing, simple port checks, file transfer, shells.
 
- `-l`: listen mode
- `-p <port>`: port (listen mode on some versions)
- `-v`: verbose; `-n`: no DNS lookups
- `-z`: scan without sending data
- `-u`: UDP
- `-w <sec>`: timeout
- `-k`: keep listening after a client disconnects
 
```bash
nc -v 10.10.10.5 80                      # connect / grab banner
nc -zv 10.10.10.5 20-100                 # port scan a range
nc -lvnp 4444                            # listener
nc -l -p 9000 > received.bin             # receive a file
nc 10.10.10.5 9000 < file.bin            # send a file
```
 
### ssh
**Use:** Secure remote login and command execution; also tunneling.
 
- `ssh user@host`: log in
- `-p <port>`: non-default port
- `-i <keyfile>`: identity (private key); key must be `chmod 600`
- `-v` / `-vv` / `-vvv`: debug output
- `-L <local>:<host>:<remote>`: local port forward
- `-R <remote>:<host>:<local>`: remote port forward
- `-D <port>`: SOCKS proxy (dynamic forward)
- `-N`: no remote command (tunnel only); `-f`: go to background
- `-J <jump_host>`: connect via a jump host
- `-o StrictHostKeyChecking=no`: skip host key prompt (lab use only)
- `ssh user@host '<command>'`: run a single command
 
```bash
ssh -i key.pem -p 2222 user@10.10.10.5
ssh -L 8080:127.0.0.1:80 user@10.10.10.5     # reach an internal web server at localhost:8080
ssh -D 1080 -N user@10.10.10.5               # SOCKS proxy
```
 
### scp
**Use:** Secure Copy Protocol: copy files to or from a remote server over SSH.
 
- Syntax: `scp [options] <source> <destination>`, remote form is `user@host:/path`
- `-r`: copy directories recursively
- `-P <port>`: port (**capital P**, unlike `ssh -p`)
- `-i <key>`: identity file
- `-C`: compress
- `-p`: preserve times and modes
 
```bash
scp file.txt user@10.10.10.5:/tmp/          # upload
scp user@10.10.10.5:/etc/passwd .           # download
scp -r -P 2222 user@host:/var/www ./site    # download a directory
```
 
### unzip
**Use:** Extract or inspect zip archives.
 
- `-l`: list contents without extracting
- `-d <dir>`: extract into a directory
- `-o`: overwrite without prompting; `-n`: never overwrite
- `-P <password>`: password for encrypted zips
- `-p <file>`: extract to stdout (pipe it)
- `-t`: test archive integrity
- `-q`: quiet
 
```bash
unzip -l archive.zip
unzip archive.zip -d out/
unzip -P secret archive.zip
```
 
### chown
**Use:** Change file owner and group.
 
- `chown <user> <file>`: change owner
- `chown <user>:<group> <file>`: change owner and group
- `chown :<group> <file>`: change group only
- `-R`: recursive
- `-h`: affect symlinks themselves
- `--reference=<file>`: copy ownership from another file
 
```bash
sudo chown alice:developers report.txt
sudo chown -R www-data:www-data /var/www/html
```
 
### file
**Use:** Identify a file's real type from its content (magic bytes), not its extension.
 
- `-b`: brief (omit filename)
- `-i` / `--mime-type`: print MIME type
- `-z`: look inside compressed files
- `-L`: follow symlinks
- `-s`: read special files (block/char devices)
 
```bash
file mystery.bin
file -i document.pdf
file -s /dev/sda1
```
 
---
 
## 2. Shell Commands
 
### Navigation
 
#### ls
**Use:** List directory contents.
 
- `-l`: long format (permissions, owner, size, date)
- `-a`: include hidden files (starting with `.`)
- `-h`: human-readable sizes (with `-l`)
- `-t`: sort by modification time; `-r`: reverse; `-S`: sort by size
- `-R`: recursive
- `-d`: list the directory itself, not its contents
 
```bash
ls -lah
ls -ltr
```
 
#### cd
**Use:** Change directory.
 
- `cd <dir>`: go to a directory
- `cd ..`: up one level
- `cd ~` or `cd`: home directory
- `cd -`: previous directory
 
#### pwd
**Use:** Print the absolute path of the current directory.
 
- `-P`: resolve symlinks (physical path); `-L`: logical path (default)
 
### Viewing and Reading Files
 
#### cat
**Use:** Concatenate file contents and print them. Most often used with a single file.
 
- `-n`: number all lines
- `-A`: show non-printing characters (`$` at line ends, `^I` for tabs)
- `-s`: squeeze repeated blank lines
 
```bash
cat file.txt
cat a.txt b.txt > combined.txt
```
 
#### less
**Use:** Display a file one screen at a time (scroll backwards and forwards).
 
- `-N`: show line numbers
- `-S`: do not wrap long lines
- `-i`: case-insensitive search
- Keys: `Space` next page, `b` back, `/pattern` search, `n` next match, `g` / `G` top / bottom, `q` quit
 
#### more
**Use:** Precursor to `less`; does the same thing but with less ability to scroll backwards.
 
- `Space` next page, `Enter` next line, `q` quit
 
#### head
**Use:** Display the first bytes or lines of a file (default 10 lines).
 
- `-n x`: first `x` lines (`-n -x` = all but the last `x`)
- `-c x`: first `x` bytes
 
```bash
head -n 5 file.txt
head -c 16 binary.bin | xxd
```
 
#### tail
**Use:** Display the last bytes or lines of a file (default 10 lines).
 
- `-n x`: last `x` lines (`-n +x` = from line `x` onward)
- `-c x`: last `x` bytes
- `-f`: follow, keep printing as the file grows (live logs)
 
```bash
tail -n 20 /var/log/syslog
tail -f /var/log/auth.log
```
 
### Searching and Text Processing
 
#### grep
**Use:** Print lines that match a pattern. (See also the full option list in section 1.)
 
- `-i` ignore case, `-r` recursive, `-n` line numbers, `-v` invert, `-E` extended regex
 
```bash
grep -rn "TODO" .
```
 
#### find
**Use:** Search for files in a directory hierarchy. (See the full option list in section 1.)
 
```bash
find . -name "index.html" -type f
```
 
#### sort
**Use:** Sort lines of text files.
 
- `-r`: reverse
- `-n`: numeric sort
- `-u`: unique (drop duplicates)
- `-k <n>`: sort by column `n`
- `-t '<sep>'`: field separator
- `-h`: human-numeric (`2K`, `1G`)
 
```bash
sort -n numbers.txt
sort -t ':' -k3 -n /etc/passwd
```
 
#### uniq
**Use:** Report or omit repeated lines. Works on **adjacent** duplicates, so run `sort` first.
 
- `-c`: prefix lines with the number of occurrences
- `-d`: only show duplicated lines
- `-u`: only show lines that appear once
- `-i`: ignore case
 
```bash
sort access.log | uniq -c | sort -rn | head      # most frequent lines
```
 
#### cut
**Use:** Remove/extract sections from each line (columns or characters).
 
- `-d '<char>'`: field delimiter
- `-f <list>`: fields to keep (e.g. `1`, `1,3`, `2-4`)
- `-c <list>`: characters to keep
- `-b <list>`: bytes to keep
- `--complement`: keep everything except the selection
 
```bash
cut -d ':' -f 1,7 /etc/passwd
```
 
#### tr
**Use:** Translate or delete characters (reads stdin only, so pipe into it).
 
- `tr '<old>' '<new>'`: replace characters (`tr 'a-z' 'A-Z'`)
- `-d '<chars>'`: delete characters
- `-s '<chars>'`: squeeze repeated characters into one
- `-c`: complement the set
 
```bash
echo "Hello" | tr 'a-z' 'A-Z'
echo "a1b2c3" | tr -d '0-9'
```
 
#### sed
**Use:** Stream editor for filtering and transforming text.
 
- `s/old/new/`: substitute first match per line; `s/old/new/g` for all matches
- `-i`: edit the file in place (`-i.bak` keeps a backup)
- `-n` with `p`: print only matching lines
- `-e <script>`: multiple expressions
- `-E`: extended regex
- `Nd` / `/pat/d`: delete line N / lines matching a pattern
 
```bash
sed 's/foo/bar/g' file.txt
sed -n '5,10p' file.txt
sed -i '/^#/d' config.conf
```
 
#### awk
**Use:** Pattern scanning and processing language; best at column-based data.
 
- `-F '<sep>'`: field separator
- `$1`, `$2`, ... `$NF`: fields; `$0`: whole line; `NR`: line number
- Syntax: `awk 'pattern { action }'`
 
```bash
awk '{print $1, $3}' file.txt
awk -F ':' '{print $1}' /etc/passwd
awk '$3 > 100' data.txt
```
 
#### xargs
**Use:** Build and run commands from standard input (turn a list into arguments).
 
- `-I {}`: placeholder for each input item
- `-n <N>`: max arguments per command
- `-P <N>`: run N processes in parallel
- `-0`: input is NUL-separated (pair with `find -print0`, safe for spaces in names)
- `-r`: do not run if input is empty
 
```bash
find . -name "*.log" | xargs rm
find . -name "*.txt" -print0 | xargs -0 grep -l "secret"
cat hosts.txt | xargs -I {} ping -c 1 {}
```
 
#### jq
**Use:** Command-line JSON processor (filter, pretty-print and transform JSON).
 
- `.`: pretty-print
- `.key`, `.a.b`, `.[0]`, `.[]`: select fields / array items / iterate
- `-r`: raw output (no quotes around strings)
- `-c`: compact output
- `select(.x == "y")`: filter; `map(...)`: transform arrays
 
```bash
curl -s http://api/items | jq '.'
cat data.json | jq -r '.users[].name'
```
 
### System and Users
 
#### which
**Use:** Show the full path of a (shell) command.
 
- `-a`: show all matches in `PATH`
 
#### id
**Use:** Print real and effective user and group IDs.
 
- `-u`: user ID only; `-g`: group ID only; `-G`: all group IDs; `-n`: names instead of numbers
 
#### whoami
**Use:** Print the effective user name.
 
#### sudo
**Use:** Execute a command as root (or another user).
 
- `-u <user>`: run as that user
- `-l`: list allowed commands
- `-s`: root shell; `-i`: login shell as root
- `-k`: forget cached credentials
 
```bash
sudo apt update
sudo -u www-data whoami
```
 
### Processes
 
#### ps
**Use:** Report a snapshot of the current processes.
 
- `aux`: all processes, user-oriented format (BSD style)
- `-ef`: all processes, full format (POSIX style)
- `-u <user>`: processes of one user
- `--forest`: tree view
- `-p <pid>`: a specific process
 
```bash
ps aux | grep nginx
ps -ef --forest
```
 
#### kill
**Use:** Send a signal to (usually terminate) a process.
 
- `kill <pid>`: polite terminate (`SIGTERM`, 15)
- `kill -9 <pid>`: force kill (`SIGKILL`)
- `kill -l`: list signals
- Related: `pkill <name>`, `killall <name>`
 
#### top
**Use:** Live view of running processes and resource usage.
 
- Keys: `q` quit, `k` kill, `M` sort by memory, `P` sort by CPU, `1` per-CPU view
- `-u <user>`: only one user's processes
- `-p <pid>`: monitor specific PIDs
 
### Files and Directories
 
#### cp
**Use:** Copy files and directories.
 
- `cp <file> <new_path>`: copy a file
- `cp -r <dir> <new_path>`: copy a directory recursively
- `-i`: prompt before overwriting; `-n`: never overwrite
- `-p`: preserve mode, ownership, timestamps
- `-a`: archive (recursive + preserve everything)
- `-v`: verbose
 
#### mv
**Use:** Move or rename files and directories.
 
- `mv <old> <new>`: rename or move
- `-i`: prompt before overwriting; `-n`: never overwrite
- `-v`: verbose
 
#### rm
**Use:** Delete files and directories. **There is no recycle bin; deletion is permanent.**
 
- `rm <file>`: delete a file
- `rm -r <dir>`: delete a directory and its contents
- `-f`: force, no prompts or errors
- `-i`: prompt before each deletion
- Be careful with `rm -rf`, there is no turning back (never run it on `/` or with unchecked variables or wildcards)
 
#### mkdir
**Use:** Make directories.
 
- `-p`: create parent directories as needed (and do not error if it exists)
- `-m <mode>`: set permissions
 
```bash
mkdir -p project/src/utils
```
 
#### touch
**Use:** Create an empty file, or update a file's timestamps.
 
- `-a`: change access time only; `-m`: modification time only
- `-t <YYYYMMDDhhmm>`: set a specific time
- `-r <ref_file>`: copy timestamps from another file
 
### Information and Help
 
#### date
**Use:** Print or format the current date/time.
 
- `+<format>`: custom format (`+%Y-%m-%d`, `+%H:%M:%S`, `+%s` for epoch)
- `-u`: UTC
- `-d '<string>'`: show a given date (`-d 'yesterday'`, `-d @1700000000`)
 
```bash
date +"%Y-%m-%d %H:%M:%S"
```
 
#### history
**Use:** Display command execution history.
 
- `history <N>`: last N commands
- `-c`: clear the history
- `!<n>`: rerun command number n; `!!`: rerun the last command; `Ctrl+R`: reverse search
 
#### man
**Use:** Display the manual page for a command.
 
- `man <cmd>`; `man <section> <cmd>` (e.g. `man 5 passwd`)
- `-k <keyword>` (same as `apropos`): search manual pages by keyword
- Keys: `/pattern` to search, `n` next match, `q` quit
- Also try `<cmd> --help`
 
### Output and Aliases
 
#### echo
**Use:** Print text or variables to the terminal.
 
- `-n`: no trailing newline
- `-e`: interpret escapes like `\n` and `\t`
 
```bash
echo "Hello $USER"
echo -e "line1\nline2"
```
 
#### tee
**Use:** Read from standard input and write to both standard output and files (save output while still seeing it).
 
- `-a`: append instead of overwrite
 
```bash
ls -l | tee listing.txt
echo "line" | sudo tee -a /etc/hosts      # write to a root-owned file
```
 
#### alias
**Use:** Define or display command shortcuts.
 
- `alias ll='ls -lah'`: define (lasts for the current session; put it in `~/.bashrc` to keep it)
- `alias`: list all aliases
- `unalias <name>`: remove
 
### Pipes, Redirection and Wildcards
 
#### `|` (pipe)
**Use:** Send the output of one command to the input of the next, to build small tools into a pipeline.
 
```bash
printf "%s" "Hello World" | tr 'l' '_'      # He__o Wor_d
ps aux | grep ssh | wc -l
```
 
#### `>` (redirect, overwrite)
**Use:** Redirect standard output into a file, **overwriting** it.
 
- `2> file`: redirect errors (stderr)
- `&> file`: redirect both stdout and stderr
- `2>/dev/null`: discard errors
- `2>&1`: send stderr to the same place as stdout
 
```bash
ls > files.txt
find / -name "*.conf" 2>/dev/null
```
 
#### `>>` (redirect, append)
**Use:** Redirect standard output into a file, **appending** to it.
 
```bash
echo "new line" >> log.txt
```
 
#### `*` (wildcard)
**Use:** Matches any number of characters (including none) in filenames; expanded by the shell.
 
```bash
ls *.txt            # all .txt files
rm backup_*         # careful!
```
 
#### `?` (wildcard)
**Use:** Matches exactly one character.
 
```bash
ls file?.txt        # file1.txt, fileA.txt, but not file10.txt
```
 
#### `~` (home directory)
**Use:** Expands to the current user's home directory (`~user` = another user's home).
 
```bash
cd ~
ls ~/Documents
```
 
