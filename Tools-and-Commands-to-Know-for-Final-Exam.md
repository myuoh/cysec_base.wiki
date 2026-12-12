# Tools and Commands
## 1. Tools

**nmap** - scan hosts/ports, detect services & versions

**curl** - send HTTP(S) requests from the command line

**smbclient** - connect to/list SMB/Windows file shares

**gobuster** - brute-force web directories/files/subdomains

**dirb** - web content/directory brute-forcer

**exiftool** - read/edit file metadata (EXIF, author, GPS)

**find** - search filesystem for files by name/type/time/perms

**grep** - search text for a pattern

**journalctl** - read systemd logs

**log show** - read macOS unified logs

**Get-WinEvent** - read Windows event logs

**dmesg** - show kernel ring buffer / boot & driver messages

**sha256sum** - Used to generate and verify SHA-256 (256-bit) checksums to confirm that a file hasn't been corrupted or altered

**sudo -l** - Displays what a user may execute and check whether there are any binaries that can be run as root with no password

**chmod** - Change permissions. Can be done using octal for example `chmod 755 <file>` and like this `chmod +x <file>` which explicitly adds execution permission for the owner.

**strings** - print the sequences of printable characters in files

**objdump** - display information from object files

**checksec** - report a binary's exploit mitigations (ASLR/NX/canary/PIE)

**ROPgadget** - find ROP gadgets in a binary for exploit chains

**gdb** - GNU debugger

qemu-img 

volatility 

**nc** - arbitrary TCP and UDP connections and listens

ssh 

**scp** - Secure Copy Protocol, copy files from a remote server

**unzip** - unzips a zip file

**chown** - Change file owner and group

file 

## 2. Shell Commands

**ls** - List directory content

**cd** - Change Directory

**pwd** - Returns the absolute path of current directory

**cat** - Concatenates file contents and prints them. Most often used with just a single file

**less** - displays the content of a file in the terminal

**more** - precursor to less, does the same thing

**head** - displays the first bytes or lines of a file. use `-c x` for bytes and `-n x` for lines

**tail** - displays the last bytes or lines of a file.

**grep** - print lines that pattern matches

**find** - search for files in a directory hierarchy (`find . -name "index.html" -type f`)

**sort** - sort lines of text files

**uniq** - report or omit repeated lines

**cut** - remove sections from each line of files

**tr** - translate or delete characters (`tr '<old>' '<new>'` or `tr -d '<char2delete>'`

**sed** - stream editor for filtering and transforming text

**awk** - pattern scanning and processing language

xargs 

**which** - shows the full path of (shell) commands

**id** - prints real and effective user and group IDs

**whoami** - prints effective user name

**ps** - report a snapshot of the current process

**kill** - terminate a process

**top** - display linux processes

**sudo** - execute command as root

**cp** - copy files and directories (`cp <file> <new_path>` for files, `cp -r <dir> <new_path>` for directories)

**mv** - move files and directories

**rm** - delete (`rm <file>` for files, `rm -r <dir>` for directories, careful with `rm -rf`, no turning back)

**mkdir** - make directory

**touch** - create file

**date** - print current date/time

**history** - display command execution history

**man** - display manual for a command

**echo** - echo to the terminal

**tee** - reads from standard input and write to standard output and files

**alias** - define or display aliases

**jq** - Command-line JSON processor

\| - Pipe, used to "pipe" process output into another process (example: `printf "%s" "Hello World" | tr 'l' '_'` 

\> - Pushes output into another file or process

\>\> - Appends output into another file or process

\* 

\? 

\~
