# Unix and Linux — A Readable Theory Study Guide

This guide explains the theory foundations of Unix/Linux in plain language: the operating system, kernel, filesystem, permissions, processes, memory, inter-process communication, networking and system administration.

It goes with [`linux_practical.md`](./linux_practical.md). Read the explanation here, then run the matching commands there on a real Linux system (a virtual machine, WSL on Windows, or a container).

## How to Study This File

1. **Read one part at a time.** There are four parts: foundations, filesystem and permissions, processes and I/O, and networking/system administration.
2. **Draw the mental model.** After each part, sketch it from memory — for example the layers from user to hardware, or the lifecycle of a process.
3. **Say it in one sentence.** The "One-line answer" boxes are written as model answers. Cover them and try to produce your own version first.
4. **Connect theory to commands.** Every idea here has a matching command in `linux_practical.md`. If you can name the command and explain what it changes, you understand the idea.
5. **Use the comparison table at the end as a self-test.** If you cannot explain a pair in the table without looking, review that section.
6. **Use the priority list at the end to plan revision.** Master the P0 items first, then P1.

> **The single most useful mental model:**
> ```text
> User → Applications → Shell / Libraries → System Calls → Kernel → Hardware
> ```
> Applications live in **user space** and ask the **kernel** for protected operations through **system calls**.

---

# Part 1 — Foundations: OS, Unix, Linux and the Kernel

## 1. Operating System (OS)

An **operating system** is system software that sits between applications/users and the computer's hardware. Applications cannot safely touch the disk, memory or CPU directly, so they ask the OS to do it on their behalf.

**What the OS is responsible for:**
- Process management
- CPU scheduling
- Memory management
- File-system management
- Device management
- Networking
- Security

**Plain-language example:** a Python program cannot directly control the disk; it asks the OS to perform the read or write operation. The OS checks permissions, decides where the data lives and performs the hardware access.

**Why it matters:** almost every Linux troubleshooting task is really about one of these responsibilities — a process stuck (CPU/process management), "disk full" (file-system management), "permission denied" (security), or "port in use" (networking).

---

## 2. Unix

**Unix** is a family of multi-user, multitasking operating systems originally developed at Bell Labs around 1969 (Ken Thompson, Dennis Ritchie and others).

**Characteristics:**
- Multi-user — several users can use the system at the same time
- Multitasking — several processes can run and share the CPU
- Portable — can be adapted to different hardware
- Strong permission/security model
- Hierarchical filesystem (a tree starting at `/`)
- Shell-based interaction
- Networking capabilities

> **One-line answer:** Unix is a multi-user, multitasking operating-system family designed around portability, security and powerful command-line tools.

---

## 3. Linux

Linux is an **open-source, Unix-like kernel** created by Linus Torvalds in 1991.

A complete Linux operating system is supplied as a **Linux distribution**, which combines the Linux kernel with libraries, utilities, services, package management and applications.

**Examples of distributions:** Ubuntu, Debian, Fedora, Arch Linux.

**Important distinction:** "Linux" technically refers to the kernel. When people say "I use Linux", they usually mean a Linux distribution built around that kernel.

---

## 4. Unix vs Linux

| Unix | Linux |
|---|---|
| Operating-system family | Unix-like kernel |
| Originated at Bell Labs | Created by Linus Torvalds in 1991 |
| Many implementations are proprietary | Kernel is open-source |
| Older OS family | Modern Unix-like kernel |

**How to understand it:** Unix is the historical family and the design tradition; Linux is a free, open-source implementation of a Unix-like system. Linux copies Unix's ideas (shell, permissions, hierarchical filesystem) without being a direct descendant of the original Unix code.

---

## 5. Linux Distribution

A **Linux distribution** is a complete OS built around the Linux kernel. It usually contains:

- Linux kernel
- System libraries
- Utilities and core tools
- Package manager
- Services
- Configuration tools
- Applications

**Example:** Ubuntu is a distribution; Linux is the kernel. Different distributions package the same kernel with different tools and defaults (for example, Ubuntu uses APT, Fedora uses DNF, Arch uses Pacman).

---

## 6. Kernel

The **kernel** is the core part of the OS responsible for managing hardware and system resources. It runs in privileged mode (kernel space) and is loaded at boot.

**Main roles:**
1. Process management
2. CPU scheduling
3. Memory management
4. File-system management
5. Device management
6. Networking
7. Security
8. System calls
9. Inter-process communication (IPC)

**Plain-language view:** the kernel is the trusted manager in the middle. User programs request services from it; the kernel enforces rules and talks to hardware.

---

## 7. Types of Kernels

### Monolithic kernel
Most OS services run in kernel space. It is fast and direct because services can call each other without crossing the user/kernel boundary, but a bug in kernel-level code can affect the whole system. **Linux is generally classified as a monolithic kernel with loadable modular support.**

### Microkernel
Only essential functionality runs in kernel space (for example scheduling, basic memory management and IPC); most services run in user space. This gives better isolation and fault containment, but communication between services has more overhead.

### Hybrid kernel
Combines design ideas from monolithic and microkernel architectures. Parts of the OS run in kernel space while some services are kept outside, as a compromise.

---

## 8. User Space vs Kernel Space

**User space:** the environment where normal applications run with restricted privileges. Examples: Python programs, browsers, editors, shells.

**Kernel space:** the privileged environment where the kernel runs and accesses critical system resources directly.

| User Space | Kernel Space |
|---|---|
| Applications run here | Kernel runs here |
| Restricted privileges | Privileged access |
| Uses system calls for protected operations | Can directly access hardware/resources |

**Why it matters:** this separation protects the system. A crashing browser should not be able to crash the kernel. When an application needs something protected, the CPU switches into kernel mode through a system call.

---

## 9. Shell

A **shell** is a command interpreter that allows users to interact with the OS.

```text
User → Shell → Kernel → Hardware
```

**What the shell does:**
1. Receives input
2. Interprets it
3. Starts programs or performs shell operations
4. Displays results

**Plain-language view:** the shell is the translator between you and the kernel. When you type `ls`, the shell finds the `ls` program in your `PATH`, starts it as a child process and shows its output.

---

## 10. Bash and Shell Types

**Bash** = Bourne Again SHell. It is a widely used Unix/Linux shell supporting commands, variables, conditions, loops, functions, scripts, pipes and redirection.

**Common shells:** `sh`, `bash`, `zsh`, `ksh`, `csh`, `tcsh`, `fish`.

**Bash vs sh:** `sh` represents the traditional Bourne-shell interface and language standard; Bash is a feature-rich shell from the Bourne shell family that supports much of traditional `sh` syntax plus extras. Many systems link `sh` to a minimal POSIX-compatible shell (on Ubuntu often `dash`), so scripts written for `sh` should avoid Bash-only features.

---

## 11. Terminal, CLI and GUI

- **Terminal:** an interface through which a user interacts with a shell. It is the window or device that accepts typed input and displays output.
- **Shell:** the program that interprets commands. The terminal provides the interface; the shell interprets commands.
- **CLI:** Command Line Interface — text-based interaction with a system.
- **GUI:** Graphical User Interface — windows, buttons, menus, icons and mouse interaction.

**CLI vs GUI:** CLI is text-based and easy to script and automate; GUI is graphical and more visual. A terminal emulator runs a shell inside a window, so "terminal" and "shell" are often used casually as if they were the same — but they are different layers.

---

## 12. Unix/Linux Architecture

```text
User
 ↓
Applications
 ↓
Shell / Libraries
 ↓
System Calls
 ↓
Kernel
 ↓
Hardware
```

**How to remember it:** user-facing software never touches hardware directly. It asks libraries or the shell, which use system calls, which enter the kernel, which controls hardware.

---

## 13. Unix Philosophy

Small, focused tools that do one thing well and can be combined. Use text as a common interface, build reusable tools and automate repetitive work. **Pipes are a classic example:** `ps aux | grep python` combines one tool that lists processes with another that filters text.

---

## 14. POSIX

POSIX = **Portable Operating System Interface**. It defines standardized interfaces and behaviors for Unix-like systems to improve portability and compatibility of applications and scripts.

**Plain-language view:** POSIX is the standard that lets a program written for one POSIX-compliant system work on another with few changes. It covers system calls, shell behavior, utilities and more.

---

# Part 2 — Filesystem, Links and Permissions

## 15. Filesystem

A filesystem organizes and stores files and directories. Linux uses a hierarchical filesystem starting at `/` — the **root directory**. Everything is reachable from that single tree.

### Important directories

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/home` | Home directories of normal users |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/var` | Variable data such as logs and application data |
| `/tmp` | Temporary files |
| `/boot` | Boot-related files |
| `/dev` | Device interfaces |
| `/proc` | Virtual filesystem with process/kernel information |
| `/sys` | Virtual filesystem exposing device/kernel information |
| `/usr` | User-space programs, libraries and shared data |
| `/bin` | Essential command binaries (often linked with `/usr/bin` on modern systems) |
| `/sbin` | Traditional system-administration binaries |

### Important system files

- `/etc/passwd` — basic user account information
- `/etc/shadow` — password hashes and account security info
- `/etc/group` — group information
- `/etc/sudoers` — sudo privilege rules
- `/etc/hosts` — local hostname-to-address mappings
- `/etc/fstab` — filesystem mount configuration

**Study tip:** on a real system, inspect each path with `ls -l`. Notice which are real files and which are virtual filesystems (`/proc`, `/sys`, `/dev`).

---

## 16. Paths

- **Absolute path:** a complete location starting from `/` (for example `/home/user/project/app.py`). It does not depend on the current directory.
- **Relative path:** a location relative to the current working directory (for example `project/app.py`).

**Why it matters:** scripts and servers should usually use absolute paths for critical files because the current working directory can change. In an interactive shell, relative paths are shorter and convenient.

---

## 17. File Types

Linux treats several kinds of filesystem objects as "files":

- Regular file (`-`) — text, binary, image, etc.
- Directory (`d`)
- Symbolic link (`l`)
- Character device (`c`) — devices read/written character by character, such as terminals
- Block device (`b`) — devices read/written in blocks, such as disks
- Socket (`s`) — an endpoint for network/IPC communication
- FIFO / named pipe (`p`) — a first-in-first-out pipe visible in the filesystem

**Study tip:** `ls -l` shows the type character in the first column; `file <name>` identifies the content type of a regular file.

---

## 18. Inode

An **inode** is a filesystem data structure containing metadata about a file: file type, permissions, owner, group, size, timestamps and references to the file's data blocks. The filename itself is stored in a directory entry that points to the inode.

**Plain-language view:** the filename is a label in a directory; the inode is the file's record card with its metadata and the location of its data. Two names can point to the same inode (a hard link).

**Study tip:** `ls -li` shows inode numbers; `stat file` shows metadata.

---

## 19. Hard Link vs Symbolic Link

- **Hard link:** another directory entry referring to the same inode. Multiple filenames refer to the same underlying file; deleting one name does not remove the data while another link exists. Hard links usually cannot cross filesystems or refer to directories.
- **Symbolic (soft) link:** a separate filesystem object that stores a pathname referring to another file or directory. It works like a shortcut; it can cross filesystems and can point to directories, but it becomes broken if the target disappears.

| Hard Link | Soft Link |
|---|---|
| Refers to same inode | Refers to a pathname |
| Same underlying file | Separate filesystem object |
| Usually cannot cross filesystems | Can cross filesystems |
| Usually cannot reference directories | Can reference directories |
| Survives deletion of original filename | Breaks if target disappears |

**Commands:** `ln target link` creates a hard link; `ln -s target link` creates a symbolic link.

---

## 20. File Permissions

Linux permissions control access for three categories:

- **Owner** (user)
- **Group**
- **Others**

And three basic permission types:

- **Read (`r`)**
- **Write (`w`)**
- **Execute (`x`)**

### Meaning on regular files
- Read: view contents
- Write: modify contents
- Execute: run the file as a program (if other requirements are met)

### Meaning on directories
- Read: list directory entries
- Write: create/delete/rename entries (subject to other permissions)
- Execute: enter/traverse the directory and access entries

**Note:** directory execute (`x`) is what lets you `cd` into a directory or access a file inside it. Without `x`, read permission alone only lets you see the names, not access the files.

### Numeric permissions

```text
Read    = 4
Write   = 2
Execute = 1
```

Examples:
```text
7 = rwx
6 = rw-
5 = r-x
4 = r--
755 = owner rwx, group r-x, others r-x
644 = owner rw-, group r--, others r--
```

**How to calculate:** add the values that should be allowed for each category. `7 = 4+2+1` (rwx), `6 = 4+2` (rw-), `5 = 4+1` (r-x), `4 = 4` (r--).

---

## 21. chmod, chown, chgrp

- `chmod` changes permissions.
- `chown` changes ownership (owner and optionally group).
- `chgrp` changes group ownership.

**Memory aid:** **chmod = what can you do? chown = who owns it?**

```bash
chmod 755 script.sh          # permissions
chmod +x script.sh           # add execute
chown user:group file        # owner and group
chgrp developers file        # group only
```

---

## 22. sudo, su, Root and Least Privilege

- **Root:** the Unix/Linux superuser with extensive privileges over the system. The root account (UID 0) can do almost anything.
- **sudo:** allows an authorized user to execute a command with another user's privileges, commonly root privileges. It supports least privilege because elevated privileges can be granted only when needed, and the action can be logged.
- **su:** substitute user — switches the effective user identity/session, commonly to root. It starts a new shell as that user and normally requires that user's password.

**sudo vs su:** `sudo` runs a particular operation with another user's privileges; `su` switches to another user identity/session.

**Principle of least privilege:** give users, processes or applications only the permissions needed to perform their task. For example, a web app that only reads files should not run as root. This limits the damage if the app is compromised.

---

## 23. umask

`umask` is the **user file-creation permission mask**. It removes permission bits from the default creation permissions.

Typical base modes:
```text
Files       → 666   (rw-rw-rw-)
Directories → 777   (rwxrwxrwx)
```

With a common umask of `022`:
```text
Files       → 644   (rw-r--r--)
Directories → 755   (rwxr-xr-x)
```

**How the calculation works:** subtract the mask bits. The mask `022` removes write permission for group and others. New files get `666 - 022 = 644`; new directories get `777 - 022 = 755`.

**Important:** `umask` does not assign permissions directly; it masks/removes bits from the default mode. It is a shell/process setting inherited by child processes.

---

# Part 3 — Processes, Signals, I/O and Shell Scripting

## 24. Program vs Process

- **Program:** a passive set of instructions stored on disk (for example `calculator.py`). It does nothing until executed.
- **Process:** an instance of a program currently executing. It has resources such as a PID, memory, CPU state, file descriptors, environment and security credentials.

**Analogy:** a recipe is a program; a person actually cooking is a process. You can run the same program many times, and each run is a separate process with its own PID and memory.

---

## 25. Process IDs and States

- **PID:** Process ID assigned by the OS.
- **PPID:** Parent Process ID identifying the parent process. The parent is the process that created (forked/executed) this one.

**Common process states:** running (using the CPU), runnable/ready (waiting for CPU time), sleeping/waiting (waiting for an event or I/O), stopped (paused, for example by `SIGSTOP`), zombie (finished but not yet collected by its parent).

---

## 26. Foreground vs Background Processes

- **Foreground process:** associated with the current terminal interaction; the shell normally waits for it to finish before accepting another command.
- **Background process:** runs without occupying the foreground terminal, allowing the user to continue using the shell.

Backgrounding (`command &`) lets a process/job continue running while the shell remains available. Use `jobs`, `fg`, `bg` to manage jobs in the current shell.

---

## 27. Signals

A **signal** is a software notification delivered to a process or thread to indicate an event or request an action.

| Signal | Meaning |
|---|---|
| `SIGINT` | Interrupt request, commonly Ctrl+C |
| `SIGTERM` | Graceful termination request |
| `SIGKILL` | Forced termination; cannot be caught, blocked or ignored |
| `SIGHUP` | Historically terminal hangup; programs may handle it specially |
| `SIGSTOP` | Stops execution; cannot be caught or ignored |
| `SIGCONT` | Continues a stopped process |

**SIGTERM vs SIGKILL:** SIGTERM asks a process to terminate gracefully so it can clean up (close files, finish writes, remove temporary files). SIGKILL terminates immediately and cannot be caught. Always try `SIGTERM` (the default for `kill`) before `kill -9`.

---

## 28. Exit Code

An **exit code** (exit status) is a numeric status returned by a process when it terminates.

```text
0         → success
non-zero  → failure or another condition
```

The exact meaning of non-zero values depends on the program. In shells, `$?` holds the exit code of the last command, and commands can be chained with `&&` (run next only if success) and `||` (run next only if failure).

---

## 29. Zombie vs Orphan Process

- **Zombie:** a child process that has finished execution but whose termination status has not yet been collected by its parent (for example, the parent has not called `wait()`). It retains a process-table entry. Zombies cannot be killed with `kill`; the parent must collect them or be fixed/terminated.
- **Orphan:** a still-running child process whose original parent has terminated. The OS reparents it (usually to PID 1 or a subreaper) so it can continue to be managed.

**Memory aid:** a zombie is *finished but not collected*; an orphan is *still running but has lost its parent*.

---

## 30. Process Scheduling

**Process scheduling** is how the OS decides which runnable execution entity gets CPU time. The kernel scheduler considers priority, scheduling policy, fairness, CPU availability and state.

- **Kernel-space scheduling:** scheduling performed by the kernel scheduler to decide which kernel-schedulable entity (typically a thread) receives CPU time.
- **User-space scheduling:** scheduling performed by a user-level runtime, library or application to manage its own higher-level tasks such as user-level threads, green threads, coroutines or runtime-managed tasks. It does not replace kernel CPU scheduling.

**Key point:** kernel-space scheduling eventually controls CPU allocation; user-space scheduling operates within the CPU time available to it. (This is the same idea behind Python's asyncio/event loop versus OS threads.)

---

## 31. File Descriptors and Standard Streams

- **File descriptor:** an integer handle the OS uses to identify an open file or I/O resource for a process. Every process starts with three standard ones.
- **stdin (0):** standard input — where the process reads input, normally the keyboard or a pipe.
- **stdout (1):** standard output — normal output.
- **stderr (2):** standard error — error and diagnostic output. Separating stderr keeps error messages visible even when stdout is redirected to a file.

---

## 32. Piping and Redirection

- **Pipe (`|`):** connects the output of one process to the input of another. Example: `ls -l | grep ".py"`.
- **Redirection:** sends input/output to or from files or other streams:
  - `>` write stdout to a file (overwrite)
  - `>>` append stdout to a file
  - `<` read stdin from a file
  - `2>` redirect stderr
  - `2>&1` send stderr to the same place as stdout

**Common pattern:** `command > out.txt 2>&1` saves both normal output and errors to `out.txt`.

---

## 33. grep vs find

- **grep:** searches text content (inside files or streams). Example: `grep "error" app.log`.
- **find:** searches filesystem objects (files/directories) by name, type, size, time, permissions, etc. Example: `find . -name "*.py"`.

**Memory aid:** `find` looks *for files*; `grep` looks *inside files* for text. Combine them with `find ... -exec grep ... {} +` to search text inside matching files.

---

## 34. Shell Variables, Environment Variables and PATH

- **Shell variable:** a variable in the current shell session (for example `name=Alice`).
- **Environment variable:** a variable available to processes and child processes (for example `PATH`, `HOME`, `USER`). Exporting a variable (`export NAME=value`) puts it in the environment inherited by child processes.
- **PATH:** a colon-separated list of directories the shell searches to find executable commands when you type a command name without a path.

**Why it matters:** when a command is "not found", the cause is often that its directory is not in `PATH`. Check with `echo $PATH`, `which <command>` or `type <command>`.

---

## 35. Shell Scripting

A shell script is a file containing shell commands executed in sequence. It supports variables, conditionals, loops, functions, command-line arguments (`$1`, `$2`, `$@`, `$#`) and exit statuses (`$?`).

**Typical structure:**
```bash
#!/bin/bash
name="$1"
if [ -f "file.txt" ]; then
  echo "Hello $name"
fi
```
Make it executable with `chmod +x script.sh` and run it with `./script.sh Alice`.

---

## 36. System Calls, fork() and exec()

- **System call:** a controlled interface through which a user-space program requests a kernel service (for example reading a file or starting a process). It is the gateway from user space into the kernel.
- **`fork()`:** creates a new child process (a copy of the calling process). The child gets a new PID and its own copy of memory.
- **`exec()`:** replaces the current process image with another program. After `exec`, the same PID now runs a different program.

**Typical flow:** `fork()` → child calls `exec()` → parent waits. This is how a shell runs a command you type.

---

# Part 4 — Memory, IPC, Networking and System Administration

## 37. Memory Management

- **Virtual memory:** each process gets its own virtual address space; the OS maps it to physical memory. Programs use virtual addresses and do not see other processes' memory directly.
- **Paging:** memory is divided into fixed-size pages and frames; pages can be moved between RAM and disk. This lets the OS manage limited RAM efficiently.
- **Swap:** disk space used to hold memory pages that are not currently in RAM. Heavy swapping (thrashing) makes a system very slow.

**Why it matters:** "out of memory" issues can come from a process using too much RAM, too many processes, or swap being full. Commands such as `free -h` and `ps aux` help you investigate.

---

## 38. Inter-Process Communication (IPC)

IPC allows processes to communicate and synchronize:

- **Pipes** (anonymous/named) — one-way byte streams between processes
- **Shared memory** — a memory region mapped into multiple processes; very fast but needs synchronization
- **Message queues** — kernel-managed queues of messages
- **Semaphores** — synchronization primitives that control access to shared resources
- **Signals** — notifications sent to processes
- **Sockets** — communication endpoints that work locally or across a network

---

## 39. Networking Basics

- **IP address:** network-layer address (IPv4 like `192.168.1.10`, IPv6 like `2001:db8::1`). It identifies an interface on a network.
- **MAC address:** link-layer address of a network interface, used on local networks (for example Ethernet/Wi-Fi delivery).
- **Port:** logical endpoint for network communication (HTTP 80, HTTPS 443, SSH 22). A port identifies which service on a host should receive the data.
- **TCP:** connection-oriented, reliable, ordered delivery with retransmission, flow control and congestion control. Used by HTTP, SSH, databases and most application protocols.
- **UDP:** connectionless, lower overhead, no reliability/ordering guarantees. Used for DNS often, video streaming and games.
- **DNS:** Domain Name System — translates domain names to IP addresses.
- **Ping:** checks IP-level reachability using ICMP Echo messages; measures round-trip time. Successful ping does not prove a specific TCP/UDP service is working (ICMP may be blocked, or the service may be down while the host is reachable).
- **Firewall:** controls network traffic according to rules based on source, destination, port, protocol and interface.

**Troubleshooting idea:** reachability (ping), name resolution (DNS), port listening (`ss`) and application response (`curl`) are separate checks.

---

## 40. SSH, SCP and rsync

- **SSH (Secure Shell):** secure protocol for remote login, remote command execution, tunneling and secure communication. Default port: TCP 22.
- **SSH authentication:** password authentication or public-key authentication (the client has a private key, the server stores the corresponding public key; the private key must stay secret).
- **SCP (Secure Copy):** securely transfer files between systems over SSH-based communication. **SSH vs SCP:** SSH is remote access/command execution; SCP is file transfer.
- **rsync:** efficient file synchronization tool that transfers only changed files or changed portions when applicable. Common for backups, synchronization and deployment.

**Study tip:** `ssh user@host` logs in; `ssh user@host "uptime"` runs a remote command; `scp file user@host:/path/` copies one file; `rsync -av source/ user@host:/dest/` syncs a directory efficiently.

---

## 41. `/proc`, `/sys`, `/dev`

- `/proc`: virtual filesystem exposing process, kernel and system-state information dynamically. For example `/proc/<pid>/` describes a process, and `/proc/cpuinfo` reports CPU details.
- `/sys`: virtual filesystem exposing info/interfaces for the kernel, devices, drivers and hardware relationships.
- `/dev`: filesystem interfaces representing devices and device-related resources (disks like `/dev/sda`, terminals like `/dev/tty`).

**Note:** these are not ordinary files on disk. The kernel generates their contents on demand, which is why their sizes look strange and why they change as the system runs.

---

## 42. Daemons, systemd and systemctl

- **Daemon:** a background process that usually provides a service without direct user interaction (web server, SSH service, logging service). Traditionally its name ends in `d` (sshd, httpd).
- **systemd:** a widely used Linux system and service manager. It manages startup, services, dependencies, service states, timers, logging integration and other units.
- **systemctl:** management interface for systemd-managed units — start, stop, restart, enable, disable and check status.

```bash
systemctl status nginx
sudo systemctl restart nginx
sudo systemctl enable nginx
```

---

## 43. Logs, Cron and Package Managers

- **systemd journal / journald:** centralized logging system for system and service logs (`journalctl`). For example `journalctl -u nginx` shows logs for the nginx service.
- **Cron job:** a task scheduled to run automatically at specified times (backups, cleanup, reports). Managed with `crontab -e`; each line is a schedule followed by a command.
- **Package manager:** installs, updates, removes and manages software packages and dependencies. Examples: APT (Debian/Ubuntu), DNF (Fedora/RHEL), Pacman (Arch).

---

## 44. Process Monitoring, Profiling and Debugging

- **Process monitoring:** observing running processes and resource usage (PID, CPU, memory, state, runtime). Tools: `ps`, `top`, `htop`.
- **Profiling:** measuring runtime behavior to find performance bottlenecks (slow functions, CPU/memory usage).
- **Debugging:** finding and fixing correctness problems.
- **Linter:** static-analysis tool that inspects source code without executing it; finds style issues, possible bugs, unused variables and bad practices. Python examples: Ruff, Pylint, Flake8.
- **Debugger:** tool to pause, inspect and step through a running program (variables, call stack, flow).
- **Breakpoint:** a point where execution pauses for inspection.
- **pdb:** Python's built-in debugger.

**Debugging vs profiling:** debugging finds correctness issues; profiling finds performance bottlenecks.

---

## 45. Boot Process

```text
BIOS / UEFI
   ↓
Bootloader (e.g. GRUB)
   ↓
Linux Kernel
   ↓
Init / system manager (systemd)
   ↓
System services
   ↓
Login
```

- **BIOS:** traditional firmware that initializes hardware and starts booting.
- **UEFI:** modern firmware that initializes hardware and loads the bootloader.
- **GRUB:** common Linux bootloader that selects the kernel/OS and passes boot parameters.

**Why it matters:** when a system fails to boot, knowing this order tells you where to look: firmware settings, bootloader config, kernel messages, then systemd services.

---

## 46. "Everything Is a File"

Unix/Linux exposes many resources through file-like interfaces: regular files, devices, pipes, sockets and virtual filesystem entries. It is a useful abstraction, not a literal claim that every object is an ordinary disk file. For example, reading `/dev/urandom` gets random bytes, and writing to `/proc/sys/...` can change kernel settings.

---

## 47. Linux Security Summary

Security uses multiple layers: users, groups, permissions, ownership, authentication, sudo, process isolation, least privilege, firewall rules and security policies. No single mechanism is sufficient by itself.

**Plain-language view:** defense in depth. Strong permissions do not help if an application runs as root; a firewall does not help if services have weak passwords. Each layer limits the damage if another fails.

---

## 48. Program → Process → Kernel Relationship

```text
Program
   ↓ execution
Process
   ↓ system calls
Kernel
   ↓
CPU / Memory / Disk / Network
```

A program becomes a process when executed, and the process uses kernel services to access system resources.

---

## 49. Quick Comparison Answers

Use this table as a self-test. Cover the right column and explain each pair in your own words.

| Pair | Difference |
|---|---|
| Unix vs Linux | Unix is an OS family; Linux is an open-source Unix-like kernel |
| Shell vs Kernel | Shell interprets user commands; kernel manages resources/hardware |
| Terminal vs Shell | Terminal is the interface; shell is the command interpreter |
| Program vs Process | Program is passive instructions; process is a running instance |
| User space vs Kernel space | User space is restricted app environment; kernel space is privileged |
| Hard link vs soft link | Hard link points to same inode; soft link points to a pathname |
| Foreground vs background | Foreground is tied to current terminal; background runs independently |
| Zombie vs orphan | Zombie is finished and uncollected; orphan is running with dead parent |
| SIGTERM vs SIGKILL | SIGTERM requests graceful stop; SIGKILL forces termination |
| stdout vs stderr | stdout is normal output; stderr is error/diagnostic output |
| chmod vs chown | chmod changes permissions; chown changes ownership |
| sudo vs su | sudo runs a command with privileges; su switches user identity |
| grep vs find | grep searches text; find searches filesystem objects |
| Debugging vs profiling | Debugging fixes correctness; profiling finds performance issues |
| Kernel vs user-space scheduling | Kernel schedules CPU-executable entities; user-space runtime schedules its own tasks |

---

## 50. Priority Revision List

### P0 — Must master

Unix, Linux, kernel roles, kernel types, shell, shell types, Bash vs sh, SSH, SCP, program vs process, user vs kernel space, process scheduling, kernel vs user-space scheduling, umask.

**How to check yourself:** for each item, be able to give a one-sentence definition, an example and one practical use.

### P1 — Very important

Exit codes, signals, SIGTERM vs SIGKILL, hard vs soft links, inodes, file permissions, chmod vs chown, sudo vs su, root, foreground vs background, zombies, stdin/stdout/stderr, pipes, grep, ping, profiling, linters, debuggers, breakpoints, pdb, daemons, systemd, cron, `/proc`, `/sys`, `/dev`, system calls, `fork`/`exec`, virtual memory, IPC, networking basics, boot process, least privilege.

**How to check yourself:** match each item to the command that demonstrates it in [`linux_practical.md`](./linux_practical.md).

---

## Final Checkpoint

You are ready to move on when you can, without notes:

1. Explain what an OS does, the difference between Unix and Linux, and what a kernel and a distribution are.
2. Explain user space vs kernel space, what a system call is, and the job of a shell.
3. Describe the filesystem hierarchy, what an inode is, and the difference between a hard link and a symlink.
4. Read a permission string like `755` or `644`, explain the three categories, and use `chmod`, `chown`, `chgrp` and `umask` correctly.
5. Explain `sudo` vs `su`, root, and least privilege.
6. Explain program vs process, PIDs, states, foreground vs background, signals and exit codes.
7. Explain file descriptors, pipes and redirection, and the difference between `grep` and `find`.
8. Explain virtual memory, paging, swap and at least three IPC mechanisms.
9. Explain IP vs MAC, port, TCP vs UDP, DNS, ping, SSH, SCP and rsync.
10. Explain `/proc`, `/sys`, `/dev`, daemons, systemd, cron and package managers.
11. Explain the boot process and why security is layered.
12. Pass the comparison self-test in section 49.
