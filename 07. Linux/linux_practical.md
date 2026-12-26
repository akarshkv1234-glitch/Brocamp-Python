# Linux / Unix — Practical Commands & Scenarios

> A practical reference for the Linux commands asked in labs, interviews and real troubleshooting.

---

## 1. Navigation

### `pwd` — print working directory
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
ls -lt       # sort by modification time (newest first)
```

### `cd` — change directory
```bash
cd /etc          # absolute path
cd project       # relative path
cd ..            # parent directory
cd ~             # home directory
cd -             # previous directory
```

### `mkdir` and `rmdir`
```bash
mkdir test
mkdir -p parent/child/grandchild   # create parents as needed
rmdir emptydir                     # remove empty directory
```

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

**du vs df:** `du` shows space used by files/directories; `df` shows filesystem-level total/used/available space.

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

### `grep` — search text content
```bash
grep "error" app.log
grep -i "error" app.log       # case-insensitive
grep -r "TODO" src/           # recursive search
grep -n "main" app.py         # show line numbers
grep -v "debug" app.log       # invert match (exclude lines)
grep -c "error" app.log       # count matching lines
```

### `find` + `grep` combined
```bash
find . -name "*.py" -exec grep -n "django" {} +
```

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

Streams: stdin (0), stdout (1), stderr (2).

---

## 7. Pipes

```bash
ls -l | grep ".py"           # filter ls output
cat access.log | grep "404" | wc -l
ps aux | grep python
du -sh * | sort -h
```

A pipe sends the output of one command to the input of the next.

---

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

### Killing and controlling processes
```bash
kill 1234              # send SIGTERM (graceful) to PID 1234
kill -9 1234           # send SIGKILL (force)
kill -STOP 1234        # pause process
kill -CONT 1234        # resume process
pkill firefox          # kill by name
killall firefox        # kill all processes matching name
```

---

## 9. Jobs, Foreground and Background

```bash
sleep 100 &            # start command in background
jobs                   # list jobs in current shell
fg %1                  # bring job 1 to foreground
bg %1                  # continue job 1 in background
nohup python app.py &  # run immune to hangup, output in nohup.out
```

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

---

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

---

## 19. Links and Editors

```bash
ln file.txt hardlink.txt       # hard link
ln -s file.txt symlink.txt     # symbolic link
ls -l                          # symlink shows -> target
nano file.txt                  # simple editor
vim file.txt                   # advanced editor
```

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

---

## 21. Troubleshooting Scenarios

### Scenario 1 — Python server is not opening
```bash
ps aux | grep python
ss -tulnp | grep 8000
curl http://localhost:8000
journalctl -xe
```

### Scenario 2 — Permission denied
```bash
ls -l file.sh
chmod +x file.sh
# or check directory permissions
ls -ld /path/to/dir
```

### Scenario 3 — Disk is full
```bash
df -h
du -sh /var/log/* | sort -h
find / -type f -size +500M 2>/dev/null
```

### Scenario 4 — Process consuming too much CPU
```bash
top
ps aux --sort=-%cpu | head
kill -15 <PID>
```

### Scenario 5 — Port already in use
```bash
ss -tulnp | grep :8000
lsof -i :8000            # if installed
kill -15 <PID>
```

### Scenario 6 — Log monitoring
```bash
tail -f /var/log/nginx/access.log
journalctl -u myapp -f
```

### Scenario 7 — Find Django files containing a word
```bash
find . -name "*.py" -exec grep -n "models.Model" {} +
# or
grep -rn "def view" .
```

### Scenario 8 — Service failed to start
```bash
systemctl status myapp
journalctl -u myapp -n 100 --no-pager
```

### Scenario 9 — Secure project transfer
```bash
rsync -av project/ user@server:/home/user/project/
# or
tar -czvf project.tar.gz project/
scp project.tar.gz user@server:/home/user/
```

### Scenario 10 — Full troubleshooting workflow
1. Is the process running? → `ps` / `pgrep`
2. Is the port listening? → `ss -tulnp`
3. Can localhost reach it? → `curl`
4. Check logs → `journalctl` / `tail -f`
5. Check permissions → `ls -l`
6. Check disk → `df -h`, `du -sh`
7. Check memory → `free -h`
8. Check CPU → `top`, `ps aux --sort=-%cpu`

---

## 22. Commands to Know by Heart

### Must master
`pwd`, `ls`, `cd`, `mkdir`, `touch`, `cat`, `cp`, `mv`, `rm`, `find`, `grep`, `ps`, `kill`, `chmod`, `chown`, `ssh`, `scp`

### Strongly know
`tail`, `head`, `sort`, `uniq`, `wc`, `du`, `df`, `top`, `pgrep`, `pkill`, `jobs`, `bg`, `fg`, `nohup`, `sudo`, `su`, `env`, `export`, `which`, `curl`, `ss`, `ping`, `tar`, `systemctl`, `journalctl`, `crontab`, `ln`

### Good to know
`awk`, `sed`, `cut`, `tr`, `rsync`, `zip`/`unzip`, `ip`, `dig`, `nslookup`, `mount`, `lsblk`, `free`, `lscpu`, `uname`, `nice`, `renice`, `nano`, `vim`
