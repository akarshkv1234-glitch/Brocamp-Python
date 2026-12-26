# Unix / Linux — Complete Theory Notes

> These notes cover the theory foundations of Unix/Linux: the OS, kernel, filesystem, permissions, processes, memory, IPC, networking and system administration.

---

## 1. Operating System (OS)

An **Operating System** is system software that sits between applications/users and computer hardware.

**Key responsibilities:**
- Process management
- CPU scheduling
- Memory management
- File-system management
- Device management
- Networking
- Security

Example: a Python program cannot directly control the disk; it asks the OS to perform the operation.

---

## 2. Unix

**Unix** is a family of multi-user, multitasking operating systems originally developed at Bell Labs around 1969 (Ken Thompson, Dennis Ritchie and others).

**Characteristics:**
- Multi-user
- Multitasking
- Portable
- Strong permission/security model
- Hierarchical filesystem
- Shell-based interaction
- Networking capabilities

> **One-line answer:** Unix is a multi-user, multitasking operating-system family designed around portability, security and powerful command-line tools.

---

## 3. Linux

Linux is an **open-source, Unix-like kernel** created by Linus Torvalds in 1991.

A complete Linux operating system is supplied as a **Linux distribution**, which combines the Linux kernel with libraries, utilities, services, package management and applications.

Examples: Ubuntu, Debian, Fedora, Arch Linux.

---

## 4. Unix vs Linux

| Unix | Linux |
|---|---|
| Operating-system family | Unix-like kernel |
| Originated at Bell Labs | Created by Linus Torvalds in 1991 |
| Many implementations are proprietary | Kernel is open-source |
| Older OS family | Modern Unix-like kernel |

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

Example: Ubuntu is a distribution; Linux is the kernel.

---

## 6. Kernel

The **kernel** is the core part of the OS responsible for managing hardware and system resources.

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

---

## 7. Types of Kernels

### Monolithic kernel
Most OS services run in kernel space. Fast and direct, but a bug in kernel-level code can affect the whole system. Linux is generally classified as a monolithic kernel with loadable modular support.

### Microkernel
Only essential functionality runs in kernel space; most services run in user space. Better isolation, but communication overhead.

### Hybrid kernel
Combines design ideas from monolithic and microkernel architectures.

---

## 8. User Space vs Kernel Space

**User space:** environment where normal applications run with restricted privileges.
Examples: Python programs, browsers, editors, shells.

**Kernel space:** privileged environment where the kernel runs and accesses critical system resources directly.

| User Space | Kernel Space |
|---|---|
| Applications run here | Kernel runs here |
| Restricted privileges | Privileged access |
| Uses system calls for protected operations | Can directly access hardware/resources |

---

## 9. Shell

A **shell** is a command interpreter that allows users to interact with the OS.

Flow:
```text
User → Shell → Kernel → Hardware
```

The shell:
1. Receives input
2. Interprets it
3. Starts programs or performs shell operations
4. Displays results

---

## 10. Bash and Shell Types

**Bash** = Bourne Again SHell. A widely used Unix/Linux shell supporting commands, variables, conditions, loops, functions, scripts, pipes and redirection.

Common shells: `sh`, `bash`, `zsh`, `ksh`, `csh`, `tcsh`, `fish`.

**Bash vs sh:** `sh` represents the traditional Bourne-shell interface and language standard; Bash is a more feature-rich shell from the Bourne shell family supporting much of traditional `sh` syntax.

---

## 11. Terminal, CLI and GUI

- **Terminal:** an interface through which a user interacts with a shell.
- **Shell:** the program that interprets commands. The terminal provides the interface; the shell interprets commands.
- **CLI:** Command Line Interface — text-based interaction with a system.
- **GUI:** Graphical User Interface — windows, buttons, menus, icons and mouse interaction.

**CLI vs GUI:** CLI is text-based and easy to script/automate; GUI is graphical and more visual.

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

---

## 13. Unix Philosophy

Small, focused tools that do one thing well and can be combined. Use text as a common interface, build reusable tools and automate repetitive work. Pipes are a classic example.

---

## 14. POSIX

POSIX = **Portable Operating System Interface**. It defines standardized interfaces and behaviors for Unix-like systems to improve portability and compatibility of applications and scripts.

---

## 15. Filesystem

A filesystem organizes and stores files and directories. Linux uses a hierarchical filesystem starting at `/` — the **root directory**.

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

---

## 16. Paths

- **Absolute path:** complete location starting from `/` (e.g. `/home/user/project/app.py`); does not depend on the current directory.
- **Relative path:** location relative to the current working directory (e.g. `project/app.py`).

---

## 17. File Types

- Regular file
- Directory
- Symbolic link
- Character device
- Block device
- Socket
- FIFO / named pipe

---

## 18. Inode

An **inode** is a filesystem data structure containing metadata about a file: file type, permissions, owner, group, size, timestamps and references to the file's data blocks. The filename itself is stored in a directory entry that points to the inode.

---

## 19. Hard Link vs Symbolic Link

- **Hard link:** another directory entry referring to the same inode. Multiple filenames refer to the same underlying file; deleting one name does not remove the data while another link exists. Usually cannot cross filesystems or refer to directories.
- **Symbolic (soft) link:** a separate filesystem object that stores a pathname referring to another file or directory. Like a shortcut; can cross filesystems and can point to directories, but becomes broken if the target disappears.

| Hard Link | Soft Link |
|---|---|
| Refers to same inode | Refers to a pathname |
| Same underlying file | Separate filesystem object |
| Usually cannot cross filesystems | Can cross filesystems |
| Usually cannot reference directories | Can reference directories |
| Survives deletion of original filename | Breaks if target disappears |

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

---

## 21. chmod, chown, chgrp

- `chmod` changes permissions.
- `chown` changes ownership (owner and optionally group).
- `chgrp` changes group ownership.

Memory aid: **chmod = what can you do? chown = who owns it?**

---

## 22. sudo, su, Root and Least Privilege

- **Root:** the Unix/Linux superuser with extensive privileges over the system.
- **sudo:** allows an authorized user to execute a command with another user's privileges, commonly root privileges. Supports least privilege because elevated privileges can be granted only when needed.
- **su:** substitute user — switches the effective user identity/session, commonly to root.

**sudo vs su:** sudo runs a particular operation with another user's privileges; su switches to another user identity/session.

**Principle of least privilege:** give users, processes or applications only the permissions needed to perform their task. A web app that only reads files should not run as root.

---

## 23. umask

`umask` is the **user file-creation permission mask**. It removes permission bits from the default creation permissions.

Typical base modes:
```text
Files       → 666
Directories → 777
```

With a common umask of `022`:
```text
Files       → 644
Directories → 755
```

Important: `umask` does not assign permissions directly; it masks/removes bits from the default mode.

---

## 24. Program vs Process

- **Program:** a passive set of instructions stored on disk (e.g. `calculator.py`). It does nothing until executed.
- **Process:** an instance of a program currently executing. It has resources such as PID, memory, CPU state, file descriptors, environment and security credentials.

Analogy: a recipe is a program; a person actually cooking is a process.

---

## 25. Process IDs and States

- **PID:** Process ID assigned by the OS.
- **PPID:** Parent Process ID identifying the parent process.
- Common process states: running, runnable/ready, sleeping/waiting, stopped, zombie.

---

## 26. Foreground vs Background Processes

- **Foreground process:** associated with the current terminal interaction; the shell normally waits for it to finish before accepting another command.
- **Background process:** runs without occupying the foreground terminal, allowing the user to continue using the shell.

Backgrounding lets a process/job continue running while the shell remains available.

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

**SIGTERM vs SIGKILL:** SIGTERM asks a process to terminate gracefully so it can clean up; SIGKILL terminates immediately and cannot be caught.

---

## 28. Exit Code

An **exit code** is a numeric status returned by a process when it terminates.

```text
0       → success
non-zero → failure or another condition
```

The exact meaning of non-zero values depends on the program.

---

## 29. Zombie vs Orphan Process

- **Zombie:** a child process that has finished execution but whose termination status has not yet been collected by its parent. It retains a process-table entry.
- **Orphan:** a still-running child process whose original parent has terminated. The OS reparents it so it can continue to be managed.

---

## 30. Process Scheduling

**Process scheduling** is how the OS decides which runnable execution entity gets CPU time. The kernel scheduler considers priority, scheduling policy, fairness, CPU availability and state.

- **Kernel-space scheduling:** scheduling performed by the kernel scheduler to decide which kernel-schedulable entity (typically a thread) receives CPU time.
- **User-space scheduling:** scheduling performed by a user-level runtime, library or application to manage its own higher-level tasks such as user-level threads, green threads, coroutines or runtime-managed tasks. It does not replace kernel CPU scheduling.

Kernel-space scheduling eventually controls CPU allocation; user-space scheduling operates within the CPU time available to it.

---

## 31. File Descriptors and Standard Streams

- **File descriptor:** an integer handle the OS uses to identify an open file or I/O resource for a process.
- **stdin (0):** standard input.
- **stdout (1):** standard output (normal output).
- **stderr (2):** standard error/diagnostic output.

---

## 32. Piping and Redirection

- **Pipe (`|`):** connects the output of one process to the input of another.
- **Redirection:** sends input/output to or from files or other streams:
  - `>` write stdout to a file (overwrite)
  - `>>` append stdout to a file
  - `<` read stdin from a file
  - `2>` redirect stderr
  - `2>&1` send stderr to the same place as stdout

---

## 33. grep vs find

- **grep:** searches text content (inside files or streams).
- **find:** searches filesystem objects (files/directories) by name, type, size, time, permissions, etc.

---

## 34. Shell Variables, Environment Variables and PATH

- **Shell variable:** variable in the current shell session.
- **Environment variable:** variable available to processes and child processes (e.g. `PATH`, `HOME`, `USER`).
- **PATH:** a list of directories the shell searches to find executable commands.
- Exporting a variable (`export NAME=value`) makes it available to child processes.

---

## 35. Shell Scripting

A shell script is a file containing shell commands executed in sequence. Supports variables, conditionals, loops, functions, command-line arguments (`$1`, `$2`, `$@`, `$#`) and exit statuses (`$?`).

---

## 36. System Calls, fork() and exec()

- **System call:** a controlled interface through which a user-space program requests a kernel service.
- **`fork()`:** creates a new child process (a copy of the calling process).
- **`exec()`:** replaces the current process image with another program.

Typical flow: `fork()` → child calls `exec()` → parent waits.

---

## 37. Memory Management

- **Virtual memory:** each process gets its own virtual address space; the OS maps it to physical memory.
- **Paging:** memory is divided into fixed-size pages and frames; pages can be moved between RAM and disk.
- **Swap:** disk space used to hold memory pages that are not currently in RAM.

---

## 38. Inter-Process Communication (IPC)

IPC allows processes to communicate and synchronize:
- **Pipes** (anonymous/named)
- **Shared memory**
- **Message queues**
- **Semaphores** (synchronization)
- **Signals**
- **Sockets**

---

## 39. Networking Basics

- **IP address:** network-layer address (IPv4 like `192.168.1.10`, IPv6 like `2001:db8::1`).
- **MAC address:** link-layer address of a network interface, used on local networks.
- **Port:** logical endpoint for network communication (HTTP 80, HTTPS 443, SSH 22).
- **TCP:** connection-oriented, reliable, ordered delivery with retransmission, flow control and congestion control.
- **UDP:** connectionless, lower overhead, no reliability/ordering guarantees.
- **DNS:** Domain Name System — translates domain names to IP addresses.
- **Ping:** checks IP-level reachability using ICMP Echo messages; measures round-trip time. Successful ping does not prove a specific TCP/UDP service is working.
- **Firewall:** controls network traffic according to rules based on source, destination, port, protocol and interface.

---

## 40. SSH, SCP and rsync

- **SSH (Secure Shell):** secure protocol for remote login, remote command execution, tunneling and secure communication. Default port: TCP 22.
- **SSH authentication:** password authentication or public-key authentication (client has private key, server has corresponding public key; private key must stay secret).
- **SCP (Secure Copy):** securely transfer files between systems over SSH-based communication. **SSH vs SCP:** SSH is remote access/command execution; SCP is file transfer.
- **rsync:** efficient file synchronization tool that transfers only changed files or changed portions when applicable. Common for backups, synchronization and deployment.

---

## 41. `/proc`, `/sys`, `/dev`

- `/proc`: virtual filesystem exposing process, kernel and system-state information dynamically.
- `/sys`: virtual filesystem exposing info/interfaces for the kernel, devices, drivers and hardware relationships.
- `/dev`: filesystem interfaces representing devices and device-related resources (disks, terminals, etc.).

---

## 42. Daemons, systemd and systemctl

- **Daemon:** a background process that usually provides a service without direct user interaction (web server, SSH service, logging service).
- **systemd:** a widely used Linux system and service manager. Manages startup, services, dependencies, service states, timers, logging integration and other units.
- **systemctl:** management interface for systemd-managed units — start, stop, restart, enable, disable and check status.

---

## 43. Logs, Cron and Package Managers

- **systemd journal / journald:** centralized logging system for system and service logs (`journalctl`).
- **Cron job:** a task scheduled to run automatically at specified times (backups, cleanup, reports). Managed with `crontab`.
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
- **GRUB:** common Linux bootloader that selects kernel/OS and passes boot parameters.

---

## 46. "Everything Is a File"

Unix/Linux exposes many resources through file-like interfaces: regular files, devices, pipes, sockets and virtual filesystem entries. It is a useful abstraction, not a literal claim that every object is an ordinary disk file.

---

## 47. Linux Security Summary

Security uses multiple layers: users, groups, permissions, ownership, authentication, sudo, process isolation, least privilege, firewall rules and security policies. No single mechanism is sufficient by itself.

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

**P0 — Must master**
Unix, Linux, kernel roles, kernel types, shell, shell types, Bash vs sh, SSH, SCP, program vs process, user vs kernel space, process scheduling, kernel vs user-space scheduling, umask.

**P1 — Very important**
Exit codes, signals, SIGTERM vs SIGKILL, hard vs soft links, inodes, file permissions, chmod vs chown, sudo vs su, root, foreground vs background, zombies, stdin/stdout/stderr, pipes, grep, ping, profiling, linters, debuggers, breakpoints, pdb, daemons, systemd, cron, `/proc`, `/sys`, `/dev`, system calls, `fork`/`exec`, virtual memory, IPC, networking basics, boot process, least privilege.
