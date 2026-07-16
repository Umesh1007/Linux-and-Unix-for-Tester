# Linux & Unix Commands & Concepts for Software Testers

A quick reference guide covering essential Linux/Unix commands and concepts that every software tester should know.

---

## File & Directory Commands

| Command | Description | Example |
|---------|-------------|---------|
| `ls` | List files and directories | `ls -la` (list all with details) |
| `cd` | Change directory | `cd /var/log` |
| `pwd` | Print working directory | `pwd` |
| `mkdir` | Create a directory | `mkdir -p test/reports` |
| `rmdir` | Remove empty directory | `rmdir old_dir` |
| `rm` | Remove files/directories | `rm -rf temp/` (force recursive) |
| `cp` | Copy files/directories | `cp -r src/ backup/` |
| `mv` | Move or rename files | `mv report.log archive/` |
| `touch` | Create empty file or update timestamp | `touch test_results.txt` |
| `find` | Search for files/directories | `find . -name "*.log"` |
| `tree` | Show directory tree | `tree -L 2` (depth 2) |

## Viewing & Editing Files

| Command | Description | Example |
|---------|-------------|---------|
| `cat` | Display file contents | `cat error.log` |
| `less` | View file page-by-page | `less large_file.log` |
| `head` | Show first N lines | `head -n 20 app.log` |
| `tail` | Show last N lines / follow | `tail -f app.log` (live tail) |
| `nl` | Number lines of a file | `nl config.txt` |
| `wc` | Count lines, words, chars | `wc -l test_cases.txt` |
| `sort` | Sort lines of text | `sort results.csv` |
| `uniq` | Remove duplicate lines | `sort file \| uniq` |
| `diff` | Compare two files | `diff expected.txt actual.txt` |
| `vim` / `nano` | Text editors | `vim test_plan.md` |

## File Permissions & Ownership

| Command | Description | Example |
|---------|-------------|---------|
| `chmod` | Change file permissions | `chmod +x script.sh` |
| `chown` | Change file owner | `chown tester:qa report.log` |
| `umask` | Set default permissions | `umask 022` |
| `ls -l` | View permissions | `ls -l` (shows `-rwxr-xr--`) |

Permission format: `-rwxr-xr--` = owner (rwx), group (r-x), others (r--).

## Process Management

| Command | Description | Example |
|---------|-------------|---------|
| `ps` | List running processes | `ps aux` (all users) |
| `top` / `htop` | Real-time process monitor | `top` |
| `kill` | Terminate a process | `kill -9 1234` (force kill) |
| `pgrep` | Find process by name | `pgrep -l nginx` |
| `pkill` | Kill process by name | `pkill -f "node app.js"` |
| `nohup` | Run command immune to hangups | `nohup ./test_suite.sh &` |
| `&` | Run command in background | `./run_tests.sh &` |
| `jobs` | List background jobs | `jobs` |
| `fg` / `bg` | Bring job to foreground / background | `fg %1` |

## Text Processing & Searching

| Command | Description | Example |
|---------|-------------|---------|
| `grep` | Search for patterns in files | `grep -rn "ERROR" /var/log/` |
| `egrep` | Extended grep (regex support) | `egrep "error\|fail" *.log` |
| `sed` | Stream editor (find & replace) | `sed 's/old/new/g' file.txt` |
| `awk` | Pattern scanning & processing | `awk '{print $1, $4}' access.log` |
| `cut` | Extract columns from text | `cut -d',' -f1,3 data.csv` |
| `tr` | Translate/delete characters | `cat file \| tr '[:lower:]' '[:upper:]'` |
| `xargs` | Build & execute commands from input | `find . -name "*.tmp" \| xargs rm` |

## Network Commands

| Command | Description | Example |
|---------|-------------|---------|
| `ping` | Test network connectivity | `ping -c 4 google.com` |
| `curl` | Make HTTP requests (API testing) | `curl -X GET https://api.example.com/health` |
| `wget` | Download files | `wget https://example.com/build.apk` |
| `netstat` | Network connections & stats | `netstat -tulpn` |
| `ss` | Socket statistics (modern netstat) | `ss -tuln` |
| `nslookup` | DNS lookup | `nslookup example.com` |
| `dig` | Advanced DNS queries | `dig example.com` |
| `ifconfig` / `ip` | Network interface config | `ip addr show` |
| `telnet` | Test port connectivity | `telnet localhost 8080` |
| `nc` (netcat) | Networking utility Swiss Army knife | `nc -zv localhost 3306` (port scan) |

## Disk & Storage

| Command | Description | Example |
|---------|-------------|---------|
| `df` | Disk space usage | `df -h` (human-readable) |
| `du` | Directory space usage | `du -sh *` |
| `mount` | Mount filesystems | `mount /dev/sda1 /mnt` |
| `lsblk` | List block devices | `lsblk` |
| `fdisk` | Partition table manager | `sudo fdisk -l` |

## Archiving & Compression

| Command | Description | Example |
|---------|-------------|---------|
| `tar` | Archive files | `tar -czvf archive.tar.gz /path/` |
| `zip` / `unzip` | Zip compression | `zip -r logs.zip /var/log/` |
| `gzip` / `gunzip` | Gzip compression | `gzip large_file.log` |

## Package Management

| Distribution | Command | Example |
|-------------|---------|---------|
| **Debian/Ubuntu** | `apt` | `sudo apt install nginx` |
| **RHEL/CentOS/Fedora** | `dnf` / `yum` | `sudo dnf install nginx` |
| **Arch Linux** | `pacman` | `sudo pacman -S nginx` |
| **macOS** | `brew` | `brew install wget` |

## User & Group Management

| Command | Description | Example |
|---------|-------------|---------|
| `whoami` | Current user | `whoami` |
| `id` | User & group IDs | `id` |
| `useradd` | Create user | `sudo useradd tester1` |
| `passwd` | Change password | `passwd tester1` |
| `su` | Switch user | `su - tester1` |
| `sudo` | Execute as superuser | `sudo systemctl restart nginx` |
| `groups` | List user's groups | `groups tester1` |
| `adduser` | Add user to group | `sudo adduser tester1 sudo` |

## System Monitoring & Logs

| Command | Description | Example |
|---------|-------------|---------|
| `dmesg` | Kernel ring buffer messages | `dmesg \| tail` |
| `journalctl` | Query systemd journal | `journalctl -u nginx.service` |
| `uptime` | System uptime & load | `uptime` |
| `free` | Memory usage | `free -h` |
| `lscpu` | CPU information | `lscpu` |
| `uname` | System info | `uname -a` (all info) |
| `sysctl` | Kernel parameter query | `sysctl -a` |
| `lsof` | List open files | `lsof -i :8080` (who's using port 8080?) |

## Shell Concepts & Shortcuts

| Concept / Shortcut | Description |
|--------------------|-------------|
| `\|` (pipe) | Pass output of one command to another |
| `>` / `>>` | Redirect output (overwrite / append) |
| `<` | Redirect input from file |
| `2>` | Redirect stderr |
| `&>` | Redirect both stdout and stderr |
| `$?` | Exit status of last command (0 = success) |
| `!!` | Repeat last command |
| `!$` | Last argument of previous command |
| `Ctrl + C` | Kill current process |
| `Ctrl + Z` | Suspend current process |
| `Ctrl + D` | EOF / exit shell |
| `Ctrl + R` | Search command history |
| `Ctrl + L` | Clear terminal |
| `Tab` | Auto-complete commands/paths |
| Environment variables | `$HOME`, `$PATH`, `$USER` — access with `$VAR` or `${VAR}` |
| Aliases | Persistent command shortcuts: `alias ll='ls -la'` |
| Wildcards | `*` (any chars), `?` (one char), `[abc]` (set) |
| Brace expansion | `{a,b,c}` = `a b c`, `{1..5}` = `1 2 3 4 5` |
| Command substitution | `$(command)` or `` `command` `` |
| Brace block with `{ }` | Group commands in current shell |
| Subshell with `( )` | Group commands in a subshell |

## Shell Scripting Basics

| Concept | Description |
|---------|-------------|
| Shebang | `#!/bin/bash` at top of script |
| Variables | `NAME="value"` then use `$NAME` |
| Conditionals | `if [ "$VAR" = "value" ]; then ... fi` |
| Loops | `for i in {1..5}; do ... done` |
| Functions | `myfunc() { ... }` |
| `exit` | Exit script with status code |
| `source` / `.` | Run script in current shell context |
| `read` | Read user input |
| `test` / `[ ]` | Evaluate expressions |

## Testing-Specific Use Cases

| Scenario | Command/Approach |
|----------|------------------|
| Monitor live log for new errors | `tail -f app.log \| grep --line-buffered "ERROR"` |
| Count occurrences of a pattern | `grep -c "FAILED" test_output.log` |
| Find largest files/dirs | `du -sh * \| sort -rh \| head -10` |
| Watch CPU/memory during load test | `top -b -n 1 \| head -20` |
| Check if a port is open (connectivity test) | `nc -zv localhost 5432` |
| Compare two test output files | `diff expected_output.txt actual_output.txt` |
| Extract specific field from CSV/TSV | `awk -F',' '{print $2}' test_data.csv` |
| Run tests at a scheduled time | `echo "./run_tests.sh" \| at 02:00` |
| Parse JSON response from API | `curl -s https://api.example.com \| grep "status"` or use `jq` |
| Search all files for a test case ID | `grep -rn "TC-1234" ./tests/` |
| Continuously run tests on file change | `while inotifywait -e modify src/; do ./run_tests.sh; done` |
| Generate test data with seq | `seq 1 100 > test_input.txt` |
| Split a large test data file | `split -l 1000 large_data.csv chunk_` |
| Check exit code of test runner | `./run_tests.sh && echo "PASS" \|\| echo "FAIL"` |

---

---

## Other Files in This Folder

| File | Description |
|------|-------------|
| `Linux basic` | Quick notes covering fundamental Linux commands (ls, cd, grep, chmod, kill, etc.) |
| `Linux_imp.js` | Comprehensive list of 40 Linux commands useful for software testers, with brief descriptions |
| `differenceLinuxAndUnix.md` | Detailed comparison between Linux and Unix — origins, licensing, variants, POSIX, and testing recommendations |

> **Pro tip:** Pipe (`|`) is the most powerful concept for testers — you can chain commands to filter, transform, and analyze test results in real time without needing any external tool.
