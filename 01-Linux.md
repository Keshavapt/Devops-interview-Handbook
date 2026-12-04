# Linux Interview Handbook

> **Target Audience:** DevOps Engineers (4–6 Years Experience)
> **Role:** Senior DevOps / Platform Engineer
> **Interview Weightage:** ⭐⭐⭐⭐⭐

## Table of Contents


## 1. Linux Fundamentals

Linux is an open-source Unix-like operating system kernel. Most cloud infrastructure, Kubernetes worker nodes, containers, and DevOps tooling run on Linux.

### Key Concepts

| Concept | Description |

### Senior Mental Model: Cattle vs Pets

```text
Pets (Traditional Servers)                          Cattle (Linux/Containers)
├── Named individually              ├── Ephemeral, replaceable

### Important Directories

| Directory | Purpose |
| --------- | ------- |
| `/` | Root directory - top of the hierarchy |
| `/home` | User home directories |
| `/etc` | System configuration files |

### Understanding Permissions

```bash
-rwxr-xr--
```

| Part | Meaning |
| ---- | ------- |
| `-` | File type (`-`=file, `d`=directory, `l`=link) |
| `rwx` | Owner permissions (read, write, execute) |
| `r-x` | Group permissions |

### Common Commands

| Command | Description |
| ------- | ----------- |
| `useradd devops` | Create a new user |
| `userdel devops` | Delete a user |
| `usermod -aG docker devops` | Add user to a group |
| `passwd devops` | Set/change password |
| `id devops` | Show user ID and group membership |
| `whoami` | Show current user |
| `groups devops` | Show groups for a user |

### Commands

| Command | Description |
| ------- | ----------- |
| `ps -ef` | List all running processes |
| `ps aux` | List processes with resource usage |
| `ps -ef | grep nginx` | Find specific process |
| `top` | Real-time process monitoring |
| `htop` | Enhanced real-time monitoring |
| `kill PID` | Send SIGTERM (graceful stop) |
| `kill -9 PID` | Send SIGKILL (force kill) |
| `killall nginx` | Kill all processes by name |
| `pgrep -f "java"` | Find PIDs by pattern |
| `pkill -f "app.jar"` | Kill processes by pattern |


### Commands

| Command | Description |
| ------- | ----------- |
| `systemctl status nginx` | Check service status |
| `systemctl start nginx` | Start service |
| `systemctl stop nginx` | Stop service |
| `systemctl restart nginx` | Restart service |
| `systemctl reload nginx` | Reload config without restart |
| `systemctl enable nginx` | Enable on boot |
| `systemctl disable nginx` | Disable on boot |

### Commands

| Command | Description |
| ------- | ----------- |
| `free -h` | Show memory usage (human-readable) |
| `free -m` | Show memory in MB |
| `top` (then press `M`) | Sort processes by memory |
| `ps aux --sort=-%mem | head` | Top memory consumers |
| `vmstat 1` | Virtual memory statistics |
| `cat /proc/meminfo` | Detailed memory info |

### Interview Answer - Memory Full

Check:


### Commands

| Command | Description |
| ------- | ----------- |
| `top` (then press `P`) | Sort processes by CPU |
| `ps aux --sort=-%cpu | head` | Top CPU consumers |
| `uptime` | Load average |
| `lscpu` | CPU info (cores, architecture) |
| `mpstat -P ALL 1` | Per-core CPU usage |

### Load Average

### Commands

| Command | Description |
| ------- | ----------- |
| `df -h` | Filesystem disk usage |
| `df -i` | Inode usage |
| `du -sh *` | Directory sizes in current path |
| `du -sh /var/log` | Size of specific directory |
| `find / -type f -size +500M` | Find files > 500MB |
| `lsblk` | List block devices |
| `fdisk -l` | List disk partitions |

### Commands

| Command | Description |
| ------- | ----------- |
| `ip addr` | Check IP addresses |
| `ip route` | Check routing table |
| `ping host` | Test connectivity |
| `curl -v http://host` | Test HTTP endpoint |
| `nslookup host` | DNS query |
| `dig host` | Detailed DNS query |
| `ss -tulpn` | List open ports (modern) |

### grep

| Command | Description |
| ------- | ----------- |
| `grep ERROR app.log` | Search for pattern |
| `grep -i error app.log` | Case-insensitive search |
| `grep -r "ERROR" /var/log` | Recursive search |
| `grep -c "ERROR" app.log` | Count matches |
| `grep -v "INFO" app.log` | Exclude matching lines |
| `grep -A5 "ERROR" app.log` | Show 5 lines after match |
| `grep -B5 "ERROR" app.log` | Show 5 lines before match |
| `grep -rl "ERROR" /var/log` | List files containing match |

### awk

| Command | Description |
| ------- | ----------- |
| `awk '{print $1}'` | Print first column |
| `awk '{print $1, $3}'` | Print multiple columns |

### Passwordless SSH

```bash
# Generate key pair
ssh-keygen -t rsa -b 4096

# Copy public key to remote server
ssh-copy-id user@server

# Or manually
cat ~/.ssh/id_rsa.pub | ssh user@server "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

### Common SCP Commands


### Soft Link vs Hard Link

| Feature | Soft Link (symlink) | Hard Link |
| ------- | ------------------- | --------- |
| Command | `ln -s file1 file2` | `ln file1 file2` |
| Inode | Different inode | Same inode |
| Points to | Path of original file | Data on disk|
| Original deleted | Link breaks (dangling) | Still works |
| Across filesystems | Yes | No |
| For directories | Yes | No |


### Server Slow - Systematic Check

```bash
# 1. CPU
top

# 2. Memory
free -h

# 3. Disk
df -h

# 4. I/O
iostat -xz 1

# 5. Network
sar -n DEV 1

# 6. Check for zombie processes

### Crontab Format

```text
* * * * * command
| | | | |
| | | | +-- Day of week (0-7, Sun=0/7)
| | | +---- Month (1-12)
| | +------ Day of month (1-31)
| +-------- Hour (0-23)
+---------- Minute (0-59)
```

### Examples

### Linux Boot Process

```text
BIOS/UEFI
   ↓
Boot Loader (GRUB2)
   ↓
Kernel (vmlinz)
   ↓
Initramfs (initial ram filesystem)
   ↓
Init Process (systemd)
   ↓
Systemd Units / Services
   ↓
Login Prompt
```

**Key Points:**

1. **BIOS/UEFI** — Hardware initialization

### Red Hat Family (RHEL, CentOS, Fedora, Rocky)

* **Low-level tool:** `rpm` (installs `.rpm` files locally; does **not** auto-resolve dependencies).
* **High-level tool:** `yum` / `dnf` (resolves dependencies from repositories in `/etc/yum.repos.d/`).

```bash
# RPM Commands
rpm -ivh package.rpm          # Install package
rpm -e package_name           # Uninstall package
rpm -qa                       # Query all installed packages
rpm -qf /path/to/file         # Find which package owns a file

# YUM / DNF Commands
sudo yum install httpd        # Install package + dependencies
sudo yum remove httpd         # Remove package
sudo yum update               # Update all installed packages
yum list installed            # List installed packages
yum provides /usr/bin/wget    # Find package providing a file/command
```

### Debian Family (Ubuntu, Debian)

* **Low-level tool:** `dpkg` (installs `.deb` files locally; no dependency resolution).
* **High-level tool:** `apt` / `apt-get` (resolves dependencies from `/etc/apt/sources.list`).


### Archiving & Compression

| Tool | Extension | Compress Command | Extract Command |
| :--- | :--- | :--- | :--- |
| **tar** (Archive only) | `.tar` | `tar -cvf archive.tar dir/` | `tar -xvf archive.tar` |
| **tar + gzip** | `.tar.gz` / `.tgz` | `tar -czvf archive.tar.gz dir/` | `tar -xzvf archive.tar.gz` |
| **tar + bzip2** | `.tar.bz2` | `tar -cjvf archive.tar.bz2 dir/` | `tar -xjvf archive.tar.bz2` |
| **gzip / gunzip** | `.gz` | `gzip file.txt` | `gunzip file.txt.gz` |
| **zip / unzip** | `.zip` | `zip -r archive.zip dir/` | `unzip archive.zip` |

### Searching Files & Patterns

```bash
# find: Search filesystem hierarchy in real-time
find /var/log -name "*.log"             # Find by exact name pattern
find /home -iname "report*"             # Case-insensitive search
find / -type f -size +100M              # Find regular files larger than 100MB
find /etc -mtime -7                     # Modified within the last 7 days

# locate: Fast search using pre-built database (run 'sudo updatedb' to refresh)
locate passwd

# grep: Search text patterns inside files

### Partition Tables: MBR vs GPT

* **MBR** (Master Boot Record): Max 2TB disk size, up to 4 primary partitions. Older standard, bios-based.
* **GPT** (GUID Partition Table): Supports disks >2TB, up to 128 partitions. Modern standard, usually requires UEFI, stores CRC headers for corruption protection.

### Workflow: Partition Disk → Format with Filesystem → Mount Directory → Persist in /etc/fstab.

```bash
lsblk -f                          # View disks, partitions, UUIDs, and filesystems
sudo fdisk /dev/sdb               # Interactive MBR partitioning (gdisk/parted for GPT)
sudo mkfs.ext4 /dev/sdb1          # Format partition with ext4 (or mkfs.xfs)
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data    # Mount partition temporarily
df -hT                            # Check mounted filesystems & free space
du -sh /var/log/*                 # Check disk usage of specific directories
```

### Persistent Mounting (/etc/fstab)

```text
# <Device / UUID>                         <Mount Point>  <FS Type>  <Options>  <Dump> <Pass>
UUID=a1b2c3d4-5678-90ab-cdef-1234567890ab  /mnt/data      ext4       defaults   0      2
```

*(Always test `/etc/fstab` changes with `sudo mount -a` before rebooting!)*

### Storage Architectures & NFS

* **DAS (Direct Attached Storage):** Local disks directly attached to a single host.
* **NAS (Network Attached Storage):** File-level storage shared over IP networks (NFS, SMB).
* **SAN (Storage Area Network):** High-speed block-level storage over dedicated fiber/iSCSI networks.

### Mounting an NFS Share

```bash
sudo mount -t nfs 192.168.1.100:/srv/nfs/share /mnt/nfs_share
```

### LVM (Logical Volume Manager)

LVM abstracts physical drives into flexible, resizable logical storage pools:

---

## Quick Revision

| Topic | Command/Concept |
| ----- | --------------- |
| File permissions | `chmod 755`, `chown user:group` |
| Process | `ps -ef`, `top`, `kill PID` |
| Services | `systemctl start/stop/status/restart` |
| Disk | `df -h`, `du -sh` |
| Network | `ss -tulpn`, `ip addr`, `ping` |
| Memory | `free -h`, `ps aux --sort=-%mem` |
| CPU | `top`, `uptime`, `ps aux --sort=-%cpu` |
| Logs | `tail -f`, `grep ERROR`, `journalctl` |
| Text | `grep`, `awk`, `sed` |
| SSH | `ssh-keygen`, `ssh-copy-id` |
| Links | `ln -s` (soft), `ln` (hard) |
| Cron | `crontab -e`, `crontab -l` |
| Package Mgmt | `yum install`, `apt-get install` |
| Shell II | `find`, `grep`, `vi` commands |
| Storage | `lsblk`, `pvcreate`, `vgcreate`, `lvcreate`, `fstab` |

---

## Common Interview Questions

1. What is Load Average?
2. How do you troubleshoot high CPU?
3. How do you troubleshoot high memory?
4. How do you troubleshoot full disk?
5. Difference between soft link and hard link?
6. Difference between grep, awk, and sed?
7. How do you check open ports?
8. How does passwordless SSH work?
9. What is the difference between `kill` and `kill -9`?
10. What is stored under `/var`?
11. What is `strace` and how do you use it?
12. How do you debug a Bash script?
13. What is the Linux boot process?
14. How do you find and delete files older than 30 days?
15. What is the difference between `/tmp` and `/var/tmp`?
16. What is the difference between MBR and GPT partition tables?
17. How do you extend a filesystem without unmounting?
18. What are the differences between soft link and hard link in terms of inode and filesystem?
19. How do you debug a Bash script?
20. What is the difference between `copy` and `clone` in Linux virtualization?

---

# Oracle-Based Interview Positioning

Interview Answer:

In my Oracle production experience, Linux was the foundation of all infrastructure - from CI/CD runners and Kubernetes clusters to application servers. I used Linux troubleshooting skills daily to diagnose performance issues, storage problems, network connectivity, and service outages. The golden rule was always to follow the systematic troubleshooting framework: detect → assess impact → collect evidence (metrics, logs, events) → isolate the problem → fix → validate → perform RCA. I never jumped to conclusions or restarted services without understanding the root cause, which minimized mean time to resolution and prevented recurrence.

Common Linux scenarios I handled included: CrashLoopBackOff pods (mapped to container exit issues), high CPU/memory investigation, disk space management, network connectivity issues, and permission problems. I also used Linux automation (Bash scripts, cron jobs) for routine tasks like log rotation, backup verification, and system health monitoring.

---


```
Physical Volumes (PV) → Volume Group (VG) → Logical Volumes (LV) → Filesystem
```

```bash
# 1. Initialize physical disks as Physical Volumes
sudo pvcreate /dev/sdb /dev/sdc
pvs                                     # View Physical Volumes

# 2. Combine PVs into a Volume Group
sudo vgcreate vg_data /dev/sdb /dev/sdc
vgs                                     # View Volume Groups

# 3. Carve out a Logical Volume from the VG
sudo lvcreate -L 10G -n lv_app vg_data
lvs                                     # View Logical Volumes

# 4. Format and mount the Logical Volume
sudo mkfs.ext4 /dev/vg_data/lv_app
sudo mount /dev/vg_data/lv_app /mnt/app

# 5. Extend a Logical Volume + Resize Filesystem on the fly
sudo lvextend -L +5G -r /dev/vg_data/lv_app
```

---

## 20. Interview Questions & Answers

grep "ERROR" /var/log/syslog            # Basic search
grep -i "error" file.log                # Case-insensitive
grep -r "Listen 80" /etc/apache2/       # Recursive directory search
grep -v "^#" /etc/ssh/sshd_config       # Invert match (exclude commented lines)
grep -E "error|warn|fatal" app.log      # Extended regex (OR condition)
```

### I/O Redirection & Pipes

Every Linux process uses three standard streams:

* **`0` (`stdin`):** Standard Input (keyboard)
* **`1` (`stdout`):** Standard Output (terminal screen)
* **`2` (`stderr`):** Standard Error (terminal screen)

```bash
cmd > file.txt            # Redirect stdout to file (overwrite)
cmd >> file.txt           # Redirect stdout to file (append)
cmd 2> error.log          # Redirect stderr to file
cmd > all.log 2>&1        # Redirect both stdout and stderr to the same file
cmd &> /dev/null          # Discard all output and errors silently
cmd1 | cmd2               # Pipe stdout of cmd1 into stdin of cmd2
cat file.txt | tee out.txt # Print to screen AND write to file simultaneously
```

### VI / VIM Editor Quick Guide

* **Modes:**
  * **Command Mode (`Esc`):** Default mode for navigation, deleting, copying, pasting.
  * **Insert Mode (`i`, `a`, `o`):** Typing text (`i` = before cursor, `a` = after, `o` = new line below).
  * **Last-Line / Ex Mode (`:`):** Saving, quitting, searching/replacing.
* **Essential Keystrokes:**
  * Navigation: `h` (left), `j` (down), `k` (up), `l` (right), `gg` (top of file), `G` (bottom of file).
  * Edit: `x` (delete char), `dd` (delete/cut line), `yy` (yank/copy line), `p` (paste below), `u` (undo), `Ctrl+r` (redo).
  * Search & Replace: `/pattern` (`n` for next match), `:%s/old/new/g` (replace all occurrences).
  * Save/Exit: `:w` (save), `:q` (quit), `:wq` or `:x` (save & quit), `:q!` (force quit without saving).

---

## 19. Storage in Linux (Partitions, Filesystems, NFS & LVM)

```bash
# DPKG Commands
sudo dpkg -i package.deb      # Install local .deb package
sudo dpkg -r package_name     # Remove package
dpkg -l                       # List installed packages

# APT Commands (Modern user-friendly CLI; apt-get is preferred for scripts)
sudo apt update               # Refresh package repository index
sudo apt upgrade              # Upgrade all installed packages
sudo apt install nginx        # Install package + dependencies
sudo apt remove nginx         # Remove package (keep configs)
sudo apt purge nginx          # Remove package + config files
apt search <keyword>          # Search available packages
```

---

## 18. Working with Shell - II (Search, Redirection & VI)

2. **GRUB2** — Boot loader, chooses kernel
3. **Kernel** — Loads into memory, initializes devices
4. **Initramfs** — Temporary root fs for hardware loading
5. **systemd** — First process (PID 1), starts all services

### Runlevels & Systemd Targets

| Runlevel | Systemd Target | Description |
| :---: | :--- | :--- |
| **0** | `poweroff.target` | Shutdown / Halt |
| **1** | `rescue.target` | Single-user recovery mode |
| **3** | `multi-user.target` | Multi-user CLI mode (no GUI) |
| **5** | `graphical.target` | Multi-user GUI mode |
| **6** | `reboot.target` | System reboot |

```bash
systemctl get-default                       # Check default boot target
sudo systemctl set-default multi-user.target # Set default boot to CLI
```

---

## 17. Package Management (RPM/YUM & DPKG/APT)


```bash
# Every minute
* * * * * /script/check.sh

# Daily at 2 AM
0 2 * * * /script/backup.sh

# Every Sunday at 3 AM
0 3 * * 0 /script/maintenance.sh

# Every 5 minutes
*/5 * * * * /script/health-check.sh

# First day of month at midnight
0 0 1 * * /script/monthly-report.sh
```

### Cron Management

| Command | Description |
| ------- | ----------- |
| `crontab -e` | Edit crontab |
| `crontab -l` | List crontab entries|
| `crontab -r` | Remove crontab |
| `cat /var/spool/cron/user` | View user's crontab directly |

---

## 16. Linux Boot Process

ps aux | grep Z

# 7. Check system logs
journalctl -xe
```

### Troubleshooting Checklist

| Issue | Check |
| ----- | ----- |
| High CPU | `top`, `ps aux --sort=-%cpu` |
| High Memory | `free -h`, `ps aux --sort=-%mem` |
| Disk Full | `df -h`, `du -sh /*` |
| High I/O Wait | `iotop`, `iostat -xz 1` |
| Network Slow | `ss -tan`, `traceroute`, `mtr` |
| Service Down | `systemctl status`, `journalctl -u` |
| Application Crash | `tail -f /var/log/app.log` |

---

## 15. Cron Jobs & Automation

---

## 14. Linux Troubleshooting Framework

| Command | Description |
| ------- | ----------- |
| `scp file.txt user@host:/tmp` | Copy local → remote |
| `scp user@host:/tmp/file.txt .` | Copy remote → local |
| `scp -r /dir user@host:/tmp` | Copy directory recursively |
| `rsync -avz /src user@host:/dest` | Sync files (resumable) |

---

## 13. Soft Link vs Hard Link

| `awk '/ERROR/ {print}'` | Print lines matching ERROR |
| `awk -F: '{print $1}'` | Use custom delimiter |
| `awk '{sum+=$5} END {print sum}'` | Sum column values |

### sed

| Command | Description |
| ------- | ----------- |
| `sed 's/old/new/g' file` | Replace all occurrences|
| `sed -i 's/old/new/g' file` | In-place replace |
| `sed '/pattern/d' file` | Delete matching lines |
| `sed -n '10,20p' file` | Print lines 10-20 |

---

## 12. SSH & Authentication

| `netstat -tulpn` | List open ports (legacy) |
| `nc -zv host port` | Test port connectivity |
| `telnet host port` | Test port connectivity |
| `traceroute host` | Trace network path |
| `tcpdump -i eth0` | Capture network packets |
| `ss -tuan` | List TCP/UDP connections |

### Port Connectivity Check

```bash
# Using nc
nc -zv google.com 80

# Using curl
curl -v telnet://google.com:80

# Using /dev/tcp
echo > /dev/tcp/google.com/80 && echo "Open"
```

---

## 11. Log Analysis & Text Processing


### Interview Scenario - Disk 95% Full

1. Check `df -h`
2. Find large directories: `du -sh /var/*`
3. Check logs: `cd /var/log && ls -lhS`
4. Rotate/compress logs: `logrotate`
5. Remove old archives: `find /var/log -mtime +30 -delete`
6. Extend volume if required

---

## 10. Networking Commands


```text
load average: 1.20, 1.50, 2.00
```

| Value | Meaning |
| ----- | ------- |
| 1-min average | Current load |
| 5-min average | Recent trend |
| 15-min average | Historical trend |

**Interpretation:**

- Load < CPU cores → Healthy
- Load = CPU cores → Fully utilized
- Load > CPU cores → Contention (processes waiting)

### Interview Answer - High CPU

1. Run `top` to identify CPU-consuming process
2. Check `ps aux --sort=-%cpu`
3. Review application logs
4. Check if traffic spike (using netstat/ss)
5. Restart service or scale horizontally

---

## 9. Disk Management

```bash
free -h
ps aux --sort=-%mem | head -10
```

If high memory usage:

1. Identify the process using most memory
2. Check application logs for leaks
3. Restart the service if needed
4. Consider adding more memory or optimizing the app

---

## 8. CPU Troubleshooting

| `systemctl is-active nginx` | Check if running |
| `systemctl is-enabled nginx` | Check if enabled |
| `systemctl list-units --type=service` | List all services |
| `journalctl -u nginx` | View service logs |
| `journalctl -u nginx -f` | Follow service logs |

---

## 7. Memory Troubleshooting

### Process States

| State | Meaning |
| ----- | ------- |
| R | Running / Runnable |
| S | Sleeping (waiting for event) |
| D | Uninterruptible sleep (I/O) |
| Z | Zombie (terminated, not reaped) |
| T | Stopped |

---

## 6. Service Management (systemd)

| `groupadd devops-team` | Create a new group |

---

## 5. Process Management

| `r--` | Others permissions |

### Permission Numeric Values

| Permission | Symbol | Value |
| ---------- | ------ | ----- |
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |
| No permission | - | 0 |

### Common Commands

| Command | Description |
| ------- | ----------- |
| `chmod 755 script.sh` | Owner: rwx, Group: r-x, Others: r-x |
| `chmod 644 file.txt` | Owner: rw-, Group: r--, Others: r-- |
| `chmod +x script.sh` | Add execute permission for all |
| `chmod -R 755 /dir` | Recursively change permissions |
| `chown user:group file` | Change owner and group |
| `chown -R user:group /dir` | Recursively change ownership |

### umask

Defines default permissions for newly created files/directories.

```bash
umask 022  # Files: 644, Directories: 755
```

---

## 4. User & Group Management

| `/var` | Variable data - logs, mail, databases |
| `/opt` | Third-party applications |
| `/tmp` | Temporary files (cleared on reboot) |
| `/usr` | User binaries, libraries, documentation |
| `/boot` | Boot loader files (kernel, initramfs) |
| `/proc` | Virtual filesystem for process information |
| `/dev` | Device files |
| `/run` | Runtime variable data |
| `/mnt` | Temporary mount points |

### Interview Answer Example

> "The Linux File System Hierarchy Standard (FHS) provides a consistent structure across distributions. Key directories include /etc for configuration, /var for variable data like logs, /home for user data, and /bin for essential binaries. Understanding this hierarchy is critical for troubleshooting, as logs and configuration files always follow predictable paths."

---

## 3. File Permissions

├── Hand-fed, manually patched      ├── Managed by configuration management
├── Long uptime expected            ├── Auto-healed on failure
├── SSH into for debugging          ├── Fix the config, redeploy, let the controller reconcile
└── Snowflake configurations        └── Immutable infrastructure

**Senior mindset:** Never SSH into a production server to fix it manually. Fix the configuration, apply through automation, and let the system reconcile.
```

### Linux Interview Answer Example

> "Linux is the foundation of modern cloud infrastructure. Most CI/CD pipelines, Kubernetes clusters, and container runtimes run on Linux. As a DevOps Engineer, fluency in Linux is essential for troubleshooting, automation, and infrastructure management. I treat Linux servers as cattle — never manually patch or SSH into production to fix issues. Instead, I fix the configuration, apply through automation, and let the system reconcile."

---

## 2. File System Hierarchy

| ------- | ----------- |
| Kernel | Core OS component managing hardware, processes, memory |
| Shell | Command interpreter (bash, zsh, sh) |
| File System | Hierarchical structure starting from `/` |
| Everything is a file | Devices, sockets, processes are represented as files |
| Multi-user | Multiple users can work simultaneously |

- [1. Linux Fundamentals](#1-linux-fundamentals)
- [2. File System Hierarchy](#2-file-system-hierarchy)
- [3. File Permissions](#3-file-permissions)
- [4. User & Group Management](#4-user--group-management)
- [5. Process Management](#5-process-management)
- [6. Service Management (systemd)](#6-service-management-systemd)
- [7. Memory Troubleshooting](#7-memory-troubleshooting)
- [8. CPU Troubleshooting](#8-cpu-troubleshooting)
- [9. Disk Management](#9-disk-management)
- [10. Networking Commands](#10-networking-commands)
- [11. Log Analysis & Text Processing](#11-log-analysis--text-processing)
- [12. SSH & Authentication](#12-ssh--authentication)
- [13. Soft Link vs Hard Link](#13-soft-link-vs-hard-link)
- [14. Linux Troubleshooting Framework](#14-linux-troubleshooting-framework)
- [15. Cron Jobs & Automation](#15-cron-jobs--automation)
- [16. Linux Boot Process](#16-linux-boot-process)
- [17. Package Management](#17-package-management-rpmyum--dpkgapt)
- [18. Working with Shell - II (Search, Redirection & VI)](#18-working-with-shell---ii-search-redirection--vi)
- [19. Storage in Linux (Partitions, Filesystems, NFS & LVM)](#19-storage-in-linux-partitions-filesystems-nfs--lvm)
- [20. Interview Questions & Answers](#20-interview-questions--answers)
---