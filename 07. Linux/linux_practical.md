# Linux / Unix — A Readable Practical Guide

This is the hands-on companion to [`linux_theory.md`](./linux_theory.md). It lists the commands you will actually use in labs, interviews and real troubleshooting, with a short explanation of what each one does and what to check afterwards.

**You will learn to:** move around the filesystem, create and inspect files, search by name and content, process text, manage processes and jobs, handle permissions and users, inspect the network, transfer files securely, manage disks/services/logs/cron, write a small shell script, and diagnose common server problems.

## How to Study This File

1. **Use a safe practice environment.** Work in a Linux VM, WSL on Windows, or a container. Create a scratch folder and stay inside it for destructive commands:
   ```bash
   mkdir -p ~/linux-practice && cd ~/linux-practice
   ```
2. **Type commands; do not copy-paste.** Typing builds memory of flags and paths.
3. **Before pressing Enter, predict the output** — which files change, which stream is used, whether it is reversible.
4. **Check the result after each command** with `ls -l`, `stat`, `ps`, `ss`, `df` or `journalctl` as appropriate.
5. **Practise the troubleshooting scenarios at the end out loud.** Follow the same order every time: process → port → local request → logs → permissions → disk → memory → CPU.
6. **Be careful with `rm -rf`, `find ... -delete`, `kill -9`, `chmod -R` and `sudo`.** They can damage a real system. On a practice machine, understand them first.

> **Notation:** `#` lines in the examples are comments. A command shown with `<PID>` means replace `<PID>` with the actual number, for example `kill -15 1234`.

---

# Part 1 — Files, Folders and Searching

## 1. Navigation

### `pwd` — print working directory
Shows the absolute path of the directory you are currently in.
```bash
pwd
# /home/user/project
```

### `ls` — list files and directories
```bash
ls          # basic listing
ls -l       # long format: permissions, owner, size, date
ls -a       # include hidden files (dotfiles)
ls -la      # long listing including hidden files
ls -lh      # human-readable sizes
ls -lt      # sort by modification time (newest first)
```
**What to notice:** `ls -l` is how you start any permissions investigation. `-a` matters because configuration files usually start with a dot (`.bashrc`, `.env`).

### `cd` — change directory
```bash
cd /etc          # absolute path
cd project       # relative path
cd ..            # parent directory
cd ~             # home directory
cd -             # previous directory
```
**Tip:** run `pwd` after `cd` when you are unsure where you landed.

### `mkdir` and `rmdir`
```bash
mkdir test
mkdir -p parent/child/grandchild   # create parents as needed
rmdir emptydir                     # remove empty directory
```
**Note:** `rmdir` only removes empty directories. To remove a directory with contents you need `rm -r`.

---

## 2. File Creation and Management

```bash
touch file.txt          # create empty file / update timestamp
cat file.txt            # print file contents
less file.txt           # view file page by page (q to quit)
head -n 5 file.txt      # first 5 lines
tail -n 5 file.txt      # last 5 lines
tail -f app.log         # follow log file continuously

cp source.txt dest.txt  # copy file
cp -r dir1 dir2         # copy directory recursively
mv old.txt new.txt      # rename or move
rm file.txt             # remove file
rm -r directory         # remove directory recursively
rm -rf directory        # force recursive remove (dangerous)
```

**How to understand it:**
- `cat` prints the whole file and is good for short files; `less` lets you scroll through long files.
- `head`/`tail` inspect the beginning/end; `tail -f` is the standard way to watch a log while testing.
- `mv` both renames and moves because the file's location (directory entry) changes, not its contents.
- `rm -rf` is dangerous because it removes a directory tree without prompts. Double-check the path before running it.

---

## 3. File Information

```bash
file image.png          # identify file type
stat file.txt           # detailed metadata (size, inode, permissions, times)
wc -l file.txt          # count lines
wc -w file.txt          # count words
wc -c file.txt          # count bytes
du -sh folder           # disk usage of folder
df -h                   # filesystem disk space usage
```

**du vs df:** `du` shows the space used by files/directories (the contents you point it at); `df` shows filesystem-level total/used/available space (the whole mounted partition).

**When debugging "disk full":** run `df -h` first to find which filesystem is full, then `du -sh /path/* | sort -h` to find what is using the space.

---

## 4. Finding Files and Text

### `find` — search filesystem objects
```bash
find . -name "*.py"                    # all Python files below current directory
find /var/log -type f -name "*.log"
find . -type d                         # directories only
find . -size +100M                     # files larger than 100 MB
find . -mtime -1                       # modified in the last day
find . -name "*.log" -delete           # find and delete (use carefully)
```

**How to read `find`:** start with the path, then add tests (`-name`, `-type`, `-size`, `-mtime`). `-type f` means regular files; `-type d` means directories. `-delete` acts on what matched, so test first by removing `-delete` and looking at the list.

### `grep` — search text content
```bash
grep "error" app.log
grep -i "error" app.log       # case-insensitive
grep -r "TODO" src/           # recursive search
grep -n "main" app.py         # show line numbers
grep -v "debug" app.log       # invert match (exclude lines)
grep -c "error" app.log       # count matching lines
```

**Memory aid:** `find` finds *which files*; `grep` finds *which lines*.

### `find` + `grep` combined
```bash
find . -name "*.py" -exec grep -n "django" {} +
```
**What this does:** finds every `.py` file, then runs `grep -n "django"` on all of them. `{}` stands for the matched filenames; `+` batches them into fewer `grep` calls.

---

## 5. Sorting, Filtering and Text Processing

```bash
sort file.txt                 # sort lines alphabetically
sort -n numbers.txt           # numeric sort
sort -r file.txt              # reverse order
uniq file.txt                 # remove adjacent duplicate lines
sort file.txt | uniq -c       # count occurrences
cut -d',' -f1,2 data.csv      # select comma-separated fields 1 and 2
tr 'a-z' 'A-Z' < file.txt     # translate/lowercase to uppercase
awk '{print $1, $3}' file.txt # print columns 1 and 3
sed 's/old/new/g' file.txt    # substitute text
```

**Key points:**
- `uniq` only removes *adjacent* duplicates, so sort first (`sort file | uniq`).
- `cut` works on delimited fields; `awk` splits on whitespace by default and prints chosen columns.
- `sed 's/old/new/g'` prints the substituted text to the terminal; `sed -i` edits the file in place.

---

## 6. Standard Streams and Redirection

```bash
command > output.txt        # redirect stdout (overwrite)
command >> output.txt       # append stdout
command < input.txt         # redirect stdin from file
command 2> errors.txt       # redirect stderr
command > out.txt 2>&1      # send stdout and stderr to same file
command &> all.txt          # bash shorthand for both streams
```

**Streams:** stdin (0), stdout (1), stderr (2).

**Why separate them:** diagnostics go to stderr so they still appear on screen even when stdout is redirected to a file or pipe.

---

## 7. Pipes

```bash
ls -l | grep ".py"           # filter ls output
cat access.log | grep "404" | wc -l
ps aux | grep python
du -sh * | sort -h
```

A pipe sends the output of one command to the input of the next. Build pipelines one stage at a time and watch the output after each stage.

---

# Part 2 — Processes, Permissions and Users

## 8. Process Management

```bash
ps aux                 # all running processes
ps -ef                 # full-format process list
top                    # live process/resource monitor
htop                   # interactive process viewer (if installed)
pgrep python           # find PID(s) by process name
pidof python3          # PID of a running program
pstree                 # process tree
```

**How to use it:** `ps aux | grep myapp` finds whether your app is running and its PID; `top` shows CPU and memory in real time (press `q` to quit).

### Killing and controlling processes
```bash
kill 1234              # send SIGTERM (graceful) to PID 1234
kill -9 1234           # send SIGKILL (force)
kill -STOP 1234        # pause process
kill -CONT 1234        # resume process
pkill firefox          # kill by name
killall firefox        # kill all processes matching name
```

**Safe habit:** try `kill <PID>` (SIGTERM) first so the process can clean up. Use `kill -9` only when it is stuck or unresponsive.

---

## 9. Jobs, Foreground and Background

```bash
sleep 100 &            # start command in background
jobs                   # list jobs in current shell
fg %1                  # bring job 1 to foreground
bg %1                  # continue job 1 in background
nohup python app.py &  # run immune to hangup, output in nohup.out
```

**Job vs process:** shell jobs are managed per terminal session (`jobs`, `fg`, `bg`, `%1`); `nohup ... &` lets a command keep running after you log out (until it finishes or the machine restarts; for permanent services use systemd).

---

## 10. Permissions

```bash
ls -l file.txt             # view permissions
chmod 755 script.sh        # rwxr-xr-x
chmod 644 file.txt         # rw-r--r--
chmod +x script.sh         # add execute permission
chmod -R 755 directory     # recursive permission change
chown user:group file      # change owner and group
chgrp developers file      # change group
umask                      # show current umask
umask 022                  # set umask for current session
```

Typical test:
```bash
python app.py              # Permission denied
chmod +x app.py            # or run with: python3 app.py
```

**How to debug "permission denied":** run `ls -l` and `ls -ld` on the file and its parent directories. Check who owns it, whether you are the owner/group/other, and whether the needed read/write/execute bit is set. Remember that traverse permission (`x`) on each parent directory is required to reach a file.

---

## 11. Users and Privileges

```bash
whoami                     # current user
id                         # user/group IDs
who                        # logged-in users
w                          # logged-in users + activity
passwd                     # change password
sudo useradd alice         # add user
sudo usermod -aG sudo alice # add user to sudo group
sudo userdel alice         # delete user
sudo command               # run a command as root
su -                       # switch to root (login shell)
exit                       # leave user/shell
```

**Security idea:** use `sudo` for individual privileged commands rather than logging in as root. Use `su -` only when you intentionally want a full root session. Always exit back to your normal user afterwards.

---

# Part 3 — Environment, Networking and System Administration

## 12. Environment and Command Info

```bash
env                        # list environment variables
printenv PATH              # print one variable
export NAME=value          # set variable for child processes
echo $HOME                 # print shell variable
which python3              # locate executable in PATH
whereis python3            # binary, source and man pages
type ls                    # how the shell resolves a command
command -v git             # path of command
history                    # command history
man ls                     # manual page
ls --help                  # quick help
```

**Debugging use:** if a command is "not found", check `echo $PATH`, `which <command>` and `command -v <command>`. If a script behaves differently in cron than in your terminal, compare `env` output.

---

## 13. Networking

```bash
ip addr                    # network interfaces and IP addresses
ip route                   # routing table
ping google.com            # test IP reachability
ss -tulnp                  # listening ports and sockets
ss -tulnp | grep 8000      # find what is listening on port 8000
curl http://localhost:8000 # make HTTP request
curl -I https://example.com # fetch headers only
wget https://example.com/file.zip
nslookup example.com       # DNS lookup
dig example.com            # detailed DNS lookup
hostname                   # system hostname
```

**How to troubleshoot a web server:** check the process is running (`ps`/`pgrep`) → check the port is listening (`ss -tulnp | grep :8000`) → test locally (`curl http://localhost:8000`) → check logs (`journalctl` or app log). If `ping` fails, ICMP may simply be blocked; test the actual service with `curl` or `ss`.

---

## 14. SSH, SCP and rsync

```bash
ssh user@server            # remote login
ssh user@server "uptime"   # run remote command
ssh-keygen -t ed25519      # generate SSH key pair
ssh-copy-id user@server    # copy public key to server

scp file.txt user@server:/home/user/
scp -r project/ user@server:/home/user/

rsync -av project/ user@server:/home/user/project/
rsync -av --delete source/ backup/
```

**Key points:**
- SSH defaults to port 22. Key-based login uses a private key on the client and a public key in `~/.ssh/authorized_keys` on the server. Never share the private key.
- `scp -r` copies directories recursively; it is simple but re-copies everything.
- `rsync -av` re-syncs efficiently, transferring only changed files. `--delete` makes the destination match the source exactly — dangerous if used with the wrong paths.

---

## 15. Archives and Compression

```bash
tar -cvf archive.tar folder/        # create tar archive
tar -xvf archive.tar                # extract tar
tar -czvf archive.tar.gz folder/    # create gzip-compressed tar
tar -xzvf archive.tar.gz            # extract .tar.gz
gzip file.txt                       # compress file -> file.txt.gz
gunzip file.txt.gz                  # decompress
zip -r archive.zip folder/
unzip archive.zip
```

**Memory aid for `tar` flags:** `c` create, `x` extract, `t` list, `v` verbose, `f` file, `z` gzip. The pattern is `tar -czvf archive.tar.gz folder/` to pack and `tar -xzvf archive.tar.gz` to unpack.

---

## 16. Disks and Mounting

```bash
lsblk                      # list block devices
df -h                      # filesystem usage
du -sh *                   # usage of current directory contents
mount                      # list mounted filesystems
sudo mount /dev/sdb1 /mnt  # mount device
sudo umount /mnt           # unmount
```

**Warning:** mounting and unmounting require care. Make sure the device is correct and the mount point exists before running `mount`. Persistent mounts belong in `/etc/fstab`.

---

## 17. System Information

```bash
uname -a                   # kernel and system info
hostname
uptime                     # system uptime and load average
free -h                    # memory usage
lscpu                      # CPU info
lsmem                      # memory layout
date                       # current date/time
cal                        # calendar
```

**What to look for:** `uptime` load average (roughly how many processes are waiting for CPU), `free -h` to see whether swap is being used heavily, and `lscpu` for CPU count.

---

## 18. Logs, Services and Scheduling

```bash
journalctl -xe             # recent journal errors
journalctl -u nginx        # logs for one service
journalctl -f              # follow logs live

systemctl status nginx     # service status
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
sudo systemctl disable nginx

crontab -e                 # edit your cron jobs
crontab -l                 # list cron jobs
# Example: run script every day at 2 AM
0 2 * * * /home/user/backup.sh
```

**How to debug a failing service:** `systemctl status myapp` shows the current state and the last log lines; then `journalctl -u myapp -n 100 --no-pager` shows more history. `enable` makes the service start at boot; `start` starts it now.

---

## 19. Links and Editors

```bash
ln file.txt hardlink.txt       # hard link
ln -s file.txt symlink.txt     # symbolic link
ls -l                          # symlink shows -> target
nano file.txt                  # simple editor
vim file.txt                   # advanced editor
```

**What to notice:** `ls -l` displays a hard link as an ordinary file with another name (same inode), while a symbolic link shows `symlink.txt -> file.txt`. If you delete the target of a symlink, the link becomes broken.

---

## 20. Shell Scripting

```bash
#!/bin/bash

name=$1                         # first argument
echo "Hello, $name"

if [ -f "file.txt" ]; then
  echo "File exists"
fi

for i in 1 2 3; do
  echo "Number: $i"
done

count=0
while [ $count -lt 5 ]; do
  echo "Count: $count"
  count=$((count + 1))
done

greet() {
  echo "Hello from function"
}
greet
```

Run with:
```bash
chmod +x script.sh
./script.sh Alice
```

**How to understand it:**
- The first line is the **shebang** and chooses `/bin/bash` as interpreter.
- `$1` is the first command-line argument; `$2` the second; `$#` the count; `$@` all arguments.
- `[ -f "file.txt" ]` is a test that succeeds if the file exists.
- `$(( ... ))` performs arithmetic.
- To read the exit status of the last command, use `$?`.

---

## 21. Troubleshooting Scenarios

Use these as drills. Read the scenario, say the goal of each command, then run it in your practice environment or explain what you would expect on a real server.

### Scenario 1 — Python server is not opening
```bash
ps aux | grep python
ss -tulnp | grep 8000
curl http://localhost:8000
journalctl -xe
```
**How to think about it:** first check whether the Python process is running. If it is, check whether it is listening on port 8000. If it is listening, test locally with `curl`. If something fails, inspect logs. Also remember that "not opening" might mean the app is bound to `127.0.0.1` only, the wrong port, or a firewall is blocking external access.

### Scenario 2 — Permission denied
```bash
ls -l file.sh
chmod +x file.sh
# or check directory permissions
ls -ld /path/to/dir
```
**How to think about it:** distinguish "script is not executable" from "I cannot enter the directory" and "I have no read permission". Check the file owner/mode and every parent directory's execute bit.

### Scenario 3 — Disk is full
```bash
df -h
du -sh /var/log/* | sort -h
find / -type f -size +500M 2>/dev/null
```
**How to think about it:** `df -h` identifies the full filesystem. `du` ranks the biggest directories. `find` finds large files. `2>/dev/null` hides errors from unreadable directories. Be careful not to delete logs or files blindly — check what the application needs.

### Scenario 4 — Process consuming too much CPU
```bash
top
ps aux --sort=-%cpu | head
kill -15 <PID>
```
**How to think about it:** identify the exact PID and user. Confirm it is the right process. Try graceful termination (`kill -15`) first, then re-check with `ps` or `top`.

### Scenario 5 — Port already in use
```bash
ss -tulnp | grep :8000
lsof -i :8000            # if installed
kill -15 <PID>
```
**How to think about it:** the port can only be used by one listening socket (unless `SO_REUSEPORT`). Find the old server, stop it gracefully, then start the new one. On privileged ports (< 1024) you may need root/CAP_NET_BIND_SERVICE.

### Scenario 6 — Log monitoring
```bash
tail -f /var/log/nginx/access.log
journalctl -u myapp -f
```
**How to think about it:** keep one terminal following logs while you reproduce the issue in another. Press `Ctrl+C` to stop following.

### Scenario 7 — Find Django files containing a word
```bash
find . -name "*.py" -exec grep -n "models.Model" {} +
# or
grep -rn "def view" .
```
**How to think about it:** `find` restricts the search to `.py` files; `grep -rn` searches recursively with line numbers. Use the first when you want to filter by file properties; use `grep -r` when text search is enough.

### Scenario 8 — Service failed to start
```bash
systemctl status myapp
journalctl -u myapp -n 100 --no-pager
```
**How to think about it:** the status shows the exit code and recent output. The journal explains the likely cause: bad configuration, missing file, permission error, database unreachable, or port conflict.

### Scenario 9 — Secure project transfer
```bash
rsync -av project/ user@server:/home/user/project/
# or
tar -czvf project.tar.gz project/
scp project.tar.gz user@server:/home/user/
```
**How to think about it:** `rsync` is best for repeated syncs and transferring only differences. `tar` + `scp` is useful for a one-time compressed package. Verify permissions and ownership on the destination.

### Scenario 10 — Full troubleshooting workflow
1. Is the process running? → `ps` / `pgrep`
2. Is the port listening? → `ss -tulnp`
3. Can localhost reach it? → `curl`
4. Check logs → `journalctl` / `tail -f`
5. Check permissions → `ls -l`
6. Check disk → `df -h`, `du -sh`
7. Check memory → `free -h`
8. Check CPU → `top`, `ps aux --sort=-%cpu`

**Why this order:** each check rules out a common layer from the application process outward. You stop when you find the first failing layer — no need to guess.

---

## 22. Commands to Know by Heart

### Must master
`pwd`, `ls`, `cd`, `mkdir`, `touch`, `cat`, `cp`, `mv`, `rm`, `find`, `grep`, `ps`, `kill`, `chmod`, `chown`, `ssh`, `scp`

### Strongly know
`tail`, `head`, `sort`, `uniq`, `wc`, `du`, `df`, `top`, `pgrep`, `pkill`, `jobs`, `bg`, `fg`, `nohup`, `sudo`, `su`, `env`, `export`, `which`, `curl`, `ss`, `ping`, `tar`, `systemctl`, `journalctl`, `crontab`, `ln`

### Good to know
`awk`, `sed`, `cut`, `tr`, `rsync`, `zip`/`unzip`, `ip`, `dig`, `nslookup`, `mount`, `lsblk`, `free`, `lscpu`, `uname`, `nice`, `renice`, `nano`, `vim`

**How to practise these:** pick 5 commands per session and use them to solve one small task — for example "find all `.log` files over 1 MB and count the lines containing `ERROR`". Recall beats re-reading.

---

## Practical Checkpoint

You are ready when you can, from memory:

- Move around the filesystem using absolute and relative paths, and explain the difference.
- Create, copy, move and safely remove files and directories.
- Find files by name/size/type and search inside them by text.
- Explain stdout vs stderr and redirect or pipe output correctly.
- Find a process, explain what `kill` vs `kill -9` does, and manage a background job.
- Decode a permission string and fix a "permission denied" problem with `chmod`/`chown`.
- Check how a command is resolved (`which`/`type`) and inspect environment variables.
- Diagnose a web server with `ps`, `ss`, `curl`, logs and `systemctl`.
- Use SSH and transfer files with `scp` or `rsync`.
- Write and run a small shell script with an argument, a test, a loop and a function.
- Walk through all 10 troubleshooting scenarios with the reasoning behind each step.
