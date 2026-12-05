# Linux System Administration & Troubleshooting

## Scenario-Based Interview Preparation for DevOps / SRE Engineers

This guide covers 120 practical Linux interview scenarios with
explanations, commands, troubleshooting workflows, and cloud/DevOps
examples.

> **Safety first:** Commands such as `mkfs`, `fdisk`, `parted`,
> `lvextend`, `resize2fs`, `xfs_growfs`, `rm`, firewall changes, and
> process termination can affect production systems. Confirm the device,
> filesystem, mount point, backup, and maintenance window before making
> changes. Replace example values such as `/dev/nvme1n1`, `/data`,
> `<PID>`, and `<service>` with verified values from your server.

## Table of Contents

1.  [Disk Management and
    Filesystems](#1-disk-management-and-filesystems)
2.  [CPU and Memory](#2-cpu-and-memory-troubleshooting)
3.  [Processes and Services](#3-process-and-service-management)
4.  [Networking](#4-linux-networking-troubleshooting)
5.  [Logs and Troubleshooting](#5-linux-logs-and-troubleshooting)
6.  [Users, Groups and Permissions](#6-users-groups-and-permissions)
7.  [Boot and System
    Troubleshooting](#7-boot-and-system-troubleshooting)
8.  [Files and Directories](#8-file-and-directory-management)
9.  [Packages and Kernel](#9-package-management-and-kernel)
10. [Automation and Scheduling](#10-automation-and-scheduling)
11. [SSH and Security](#11-ssh-security-and-access-management)
12. [Cloud and DevOps
    Scenarios](#12-devops-and-cloud-based-linux-scenarios)
13. [Quick Command Cheat Sheet](#13-quick-command-cheat-sheet)
14. [Interview Troubleshooting
    Framework](#14-interview-troubleshooting-framework)

------------------------------------------------------------------------

# 1. Disk Management and Filesystems

## 1. A Linux server's disk usage has reached 100%. How do you troubleshoot it?

**Approach:** Identify the full filesystem, locate the space consumer,
establish why it grew, clean or expand safely, then verify.

``` bash
df -hT                         # filesystem capacity and type
df -ih                         # inode usage
lsblk -f                       # disks, partitions, filesystems
sudo du -xhd1 / 2>/dev/null | sort -h
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo find / -xdev -type f -size +500M -print 2>/dev/null
sudo lsof +L1                  # deleted files still open by processes
```

Common causes: oversized logs, application uploads, backups, container
images/layers, temporary files, runaway log generation, or a
deleted-but-open file. Do not blindly delete `/var/log/*` or
`/var/lib/*`. Identify the owner and use log rotation, application
retention, supported container cleanup, or volume expansion. Verify
using `df -hT` and check application health.

**Interview answer:** "I would first use `df` to identify the full mount
and `df -i` to rule out inode exhaustion. Then I would use `du` and
`find` to locate large directories/files, and `lsof +L1` to check
deleted-open files. After identifying the cause, I would clean only
approved data or expand the volume and filesystem. Finally, I would
verify capacity and add monitoring/retention to prevent recurrence."

## 2. How do you find which directories or files consume the most space?

``` bash
sudo du -xhd1 /var | sort -h
sudo du -ahx /var | sort -h | tail -30
sudo find /var -type f -size +1G -exec ls -lh {} \;
```

`df` measures filesystem usage; `du` estimates usage by walking
directories. `-x` prevents crossing into other filesystems.

## 3. What if `/var` or `/var/log` becomes full?

``` bash
df -hT /var
sudo du -xhd1 /var/log | sort -h
sudo journalctl --disk-usage
sudo logrotate -d /etc/logrotate.conf
```

Find the noisy service and oversized log. Use `logrotate` or journal
retention, fix excessive logging, and use the application's supported
log-reopen/restart mechanism. Journal retention can be reduced with
`journalctl --vacuum-time=7d` or `--vacuum-size=1G` only when policy
permits.

## 4. How do you increase a Linux server disk?

1.  Take/verify a backup or snapshot.
2.  Increase the cloud block volume (for example, EBS).
3.  Confirm Linux sees the larger device:

``` bash
lsblk
sudo fdisk -l
```

4.  If the filesystem is on a partition, grow the partition (example
    only):

``` bash
sudo growpart /dev/nvme1n1 1
```

5.  Grow the filesystem:

``` bash
sudo resize2fs /dev/nvme1n1p1   # ext4 partition
sudo xfs_growfs /data           # XFS mounted at /data
```

Use only the command matching the actual filesystem and layout. If LVM
is used, extend the PV/VG/LV first.

## 5. You attach a new EBS volume. How do you detect and mount it?

``` bash
lsblk
sudo lsblk -f
sudo fdisk -l
sudo nvme list                  # if nvme-cli is installed
```

On Nitro EC2 instances, EBS devices often appear as `/dev/nvme...`.
Confirm the new, empty disk before formatting.

**Only for a confirmed empty disk** (formatting destroys existing
filesystem data):

``` bash
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
df -hT /data
```

Persist the mount using its UUID in `/etc/fstab` (question 14).

## 6. How do you extend a filesystem after increasing EBS?

``` bash
lsblk -f
df -hT
sudo blkid
```

If partitioned, grow the correct partition first. Then use `resize2fs`
for ext4 or `xfs_growfs <mountpoint>` for XFS. If LVM is involved,
extend the PV/VG/LV. Verify with `df -hT`. Do not assume the disk or
partition number; inspect first.

## 7. How do you increase a partition without losing data?

Back up, inspect the partition table, confirm adjacent free space and
filesystem type, then use a suitable partition tool such as `growpart`
or `parted`. Example:

``` bash
lsblk
sudo parted -l
sudo growpart /dev/nvme1n1 1
```

Grow the filesystem afterwards. Never run `mkfs` on a partition that
contains data. Partition resizing is layout-dependent and should be
practiced in a lab first.

## 8. What is LVM? How do you extend a logical volume?

LVM provides flexible storage management: - **PV:** physical
disk/partition initialized for LVM. - **VG:** storage pool combining one
or more PVs. - **LV:** logical volume allocated from a VG.

Inspect:

``` bash
sudo pvs
sudo vgs
sudo lvs
lsblk
```

Example using a new empty disk and existing VG `vgdata`:

``` bash
sudo pvcreate /dev/nvme1n1
sudo vgextend vgdata /dev/nvme1n1
sudo lvextend -r -L +20G /dev/vgdata/lvdata
```

`-r` attempts to resize the filesystem too. Confirm the exact PV, VG, LV
and filesystem before executing. `-l +100%FREE` can allocate all free
extents if that is intended.

## 9. Explain PV, VG and LV.

PV is the physical storage contributed to LVM; VG is the combined
capacity pool; LV is the virtual block device carved out of that pool.
Commands: `pvs`, `vgs`, `lvs`, `pvdisplay`, `vgdisplay`, `lvdisplay`.

## 10. Difference between `df -h` and `du -sh`?

`df -h` reports filesystem-level used/available capacity.
`du -sh <path>` estimates the space occupied by files beneath a path.
Results can differ because of deleted-open files, reserved blocks,
filesystem metadata, sparse files, permissions, or mount boundaries.

## 11. `df` shows 100%, but `du` shows less. Why?

A common cause is a deleted file still held open by a process:

``` bash
sudo lsof +L1
```

Identify the owning service and release the file descriptor through a
controlled log reopen or service restart. Also check reserved blocks,
snapshots, permissions, and whether `du` was run on the same filesystem.

## 12. What are inodes? What if inode usage reaches 100%?

An inode stores file metadata and references to file data. Too many
small files can exhaust inodes even when free bytes remain.

``` bash
df -i
sudo find /var -xdev -type f | wc -l
```

Find directories with excessive file counts and apply application-aware
cleanup/retention. Avoid deleting unknown application data.

## 13. How do you safely clean old logs?

Preview candidates:

``` bash
sudo find /var/log -type f -mtime +30 -print
sudo logrotate -d /etc/logrotate.conf
```

Use approved retention rules. Prefer logrotate and application-supported
rotation. Delete only known archived logs after checking
compliance/retention requirements; never blindly remove active logs.

## 14. How do you permanently mount a disk after reboot?

``` bash
sudo blkid
lsblk -f
sudo mkdir -p /data
```

Add the UUID and correct filesystem type to `/etc/fstab`, for example:

``` fstab
UUID=<filesystem-uuid> /data ext4 defaults,nofail 0 2
```

For XFS, specify `xfs`. Validate before reboot:

``` bash
sudo findmnt --verify
sudo mount -a
findmnt /data
```

Back up `/etc/fstab`; an invalid entry can interrupt boot. `nofail` may
be appropriate for optional data volumes.

## 15. What if `/etc/fstab` contains an incorrect entry?

``` bash
sudo cp -a /etc/fstab /etc/fstab.bak
sudoedit /etc/fstab
sudo findmnt --verify
sudo mount -a
```

If boot is blocked, use rescue/serial console, mount the root
filesystem, correct the entry, and reboot. Do not keep rebooting without
diagnosing the mount failure.

------------------------------------------------------------------------

# 2. CPU and Memory Troubleshooting

## 16. CPU utilization is 100%. What do you do?

``` bash
uptime
top
ps -eo pid,ppid,comm,%cpu,%mem --sort=-%cpu | head
pidstat 1 5
```

Find the process, determine whether the load is sustained, inspect logs
and recent changes, and correlate with traffic. Fix the
application/workload or scale resources. Terminate only after assessing
impact. Verify CPU, latency and error rate after remediation.

## 17. How do you find the highest CPU process?

``` bash
top                 # press P to sort by CPU
ps -eo pid,user,comm,%cpu,%mem --sort=-%cpu | head -20
pidstat -u 1
```

## 18. A server is slow. How do you investigate?

``` bash
uptime
top
free -h
vmstat 1 5
iostat -xz 1 5
df -hT
ss -s
journalctl -p warning -b
```

Check CPU, memory pressure, swap, disk I/O wait, filesystem space,
network, application dependencies and recent deployments. Compare with a
baseline rather than guessing from one metric.

## 19. Memory utilization is high. How do you troubleshoot?

``` bash
free -h
ps aux --sort=-%mem | head -20
top
vmstat 1 5
```

Check `available` memory and swap activity. Linux uses spare RAM for
cache, so low `free` alone does not necessarily indicate a problem.

## 20. What happens when Linux runs out of memory?

The kernel attempts memory reclamation and may use swap. If it cannot
satisfy allocations, the OOM killer may terminate a process. Check:

``` bash
free -h
swapon --show
journalctl -k | grep -i -E 'oom|out of memory|killed process'
```

## 21. What is the OOM Killer?

It is a kernel mechanism that selects a process to terminate under
severe memory pressure. Investigate the event and the system's memory
usage; the killed process is not automatically the root cause.

``` bash
journalctl -k --since "1 hour ago" | grep -i oom
cat /proc/<PID>/oom_score
cat /proc/<PID>/oom_score_adj
```

## 22. How do you find processes using the most RAM?

``` bash
ps -eo pid,user,comm,%mem,rss --sort=-%mem | head -20
top
```

RSS is resident memory, generally displayed in KB by `ps`.

## 23. What is swap? How do you add a swap file?

Swap is disk-backed memory used when RAM is under pressure. It is much
slower than RAM and is not a replacement for adequate memory.

``` bash
swapon --show
free -h
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

Persist in `/etc/fstab`:

``` fstab
/swapfile none swap sw 0 0
```

Validate with `swapon --show`. Some filesystems require a different
swap-file creation method; follow OS/filesystem guidance.

## 24. Difference between free and available memory?

`free` is unused RAM at that moment. `available` estimates memory that
can be given to applications without swapping, including reclaimable
cache. Check `free -h` and swap-in/swap-out activity.

## 25. A process consumes too much CPU or memory. How do you stop it safely?

Inspect it first:

``` bash
ps -fp <PID>
pstree -sp <PID>
```

Prefer service manager/application shutdown:

``` bash
sudo systemctl stop <service>
sudo kill -TERM <PID>
```

Use `kill -KILL <PID>` only as a last resort; it prevents graceful
cleanup.

## 26. What is load average?

Load average is the average number of runnable and uninterruptible tasks
over 1, 5 and 15 minutes. Linux uninterruptible tasks often wait for
I/O.

``` bash
uptime
cat /proc/loadavg
nproc
```

Compare to CPU core count and inspect CPU and I/O pressure. Load average
is not identical to CPU percentage.

## 27. Load average is high but CPU usage is low. Why?

Tasks may be blocked on storage or other I/O.

``` bash
vmstat 1 5
iostat -xz 1 5
ps -eo state,pid,comm,wchan:32 | awk '$1=="D"'
```

Investigate disk latency, network filesystems, failing devices and
overloaded dependencies.

------------------------------------------------------------------------

# 3. Process and Service Management

## 28. A service is not starting. How do you troubleshoot?

``` bash
sudo systemctl status <service> --no-pager
sudo journalctl -u <service> -n 100 --no-pager
sudo systemctl cat <service>
```

Check configuration syntax, executable path, permissions, environment
variables, secrets, port conflicts, dependencies, disk and memory. Fix
the cause, restart and verify.

## 29. How do you check if a service is running?

``` bash
systemctl status nginx
systemctl is-active nginx
systemctl is-enabled nginx
```

`active` means running now; `enabled` means configured to start at boot.

## 30. How do you start, stop, restart, reload and enable a service?

``` bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl disable nginx
```

`reload` rereads configuration without a full restart if the service
supports it.

## 31. Difference between `systemctl` and `service`?

`systemctl` manages systemd units and dependencies. `service` is a
compatibility interface often used on older SysV-style systems and may
forward to systemd on modern distributions.

## 32. Process is running but application is inaccessible. What do you check?

``` bash
ps -ef | grep <process>
sudo ss -lntp
curl -v http://127.0.0.1:<port>/
sudo journalctl -u <service> -n 100
```

Check bind address, listening port, health endpoint, application logs,
firewall, reverse proxy, DNS, load balancer and upstream dependencies. A
running PID does not guarantee application health.

## 33. How do you find the process using a port?

``` bash
sudo ss -lntp
sudo lsof -i :8080
sudo fuser -v 8080/tcp
```

## 34. How do you kill a process by PID?

``` bash
ps -fp <PID>
sudo kill -TERM <PID>
```

Verify it stopped. Use `kill -KILL` only if graceful termination fails
and the impact is understood.

## 35. Difference between `kill`, `kill -9`, and `pkill`?

`kill -TERM PID` requests graceful termination. `kill -KILL PID`
forcibly terminates and cannot be caught. `pkill pattern` signals
matching processes; inspect matches with `pgrep -a` first.

## 36--37. What is a zombie/defunct process?

A zombie has exited but its parent has not collected its exit status. It
uses a process-table entry, not normal running CPU/memory. Find the
parent:

``` bash
ps -eo pid,ppid,state,comm | awk '$3=="Z"'
```

Investigate/fix the parent process. Killing the zombie itself does not
work because it has already exited.

## 38. Service failed after reboot. How do you investigate?

``` bash
systemctl is-enabled <service>
systemctl status <service>
journalctl -b -u <service>
systemctl list-dependencies <service>
```

Check enablement, boot ordering, mounts, secrets, network readiness and
dependencies.

------------------------------------------------------------------------

# 4. Linux Networking Troubleshooting

## 39. Server cannot access the internet. How do you troubleshoot?

``` bash
ip addr
ip route
ping -c 3 <default-gateway>
ping -c 3 1.1.1.1
getent hosts example.com
curl -Iv https://example.com
```

If gateway fails, check interface and route. If IP works but DNS fails,
inspect resolver. If DNS works but HTTP fails, inspect proxy, firewall,
egress rules, TLS and remote service. In cloud, check subnet routes, NAT
gateway, security groups and network ACLs.

## 40. How do you check the IP address?

``` bash
ip addr show
ip -br addr
hostname -I
```

## 41. How do you check default gateway and routes?

``` bash
ip route
ip route get 1.1.1.1
```

## 42. IP ping works but domain does not. What could be wrong?

Likely DNS resolution. Check:

``` bash
cat /etc/resolv.conf
getent hosts example.com
resolvectl status
```

Inspect resolver reachability, search domains, corporate/VPC DNS and
local caching.

## 43. How do you troubleshoot DNS?

``` bash
getent hosts example.com
dig example.com
nslookup example.com
resolvectl query example.com
```

Check records, TTL, split-horizon DNS, resolver configuration and
whether the application uses another resolver/cache.

## 44. How do you check whether a port is listening?

``` bash
sudo ss -lntup
sudo ss -lntp | grep ':8080'
```

Confirm the process is listening on the correct interface, not only
localhost.

## 45. Application runs but port 8080 is inaccessible. What do you check?

``` bash
sudo ss -lntp | grep 8080
curl -v http://127.0.0.1:8080/
sudo nft list ruleset
```

Check local health, bind address, host firewall, cloud security group,
network ACL, routing, load balancer target health and application logs.

## 46. How do you check established connections?

``` bash
ss -ant
ss -ant state established
sudo lsof -i -n -P
```

## 47. Difference between curl, wget, ping and telnet?

`curl` makes application-level requests; `wget` downloads content;
`ping` tests ICMP reachability/latency; `telnet host port` can test TCP
connectivity but is unencrypted and not suitable for secure
administration. `nc -vz host port` is often a better port test.

## 48. How do you troubleshoot SSH connectivity?

Client:

``` bash
ssh -vvv user@server
```

Server/console:

``` bash
sudo systemctl status sshd
sudo journalctl -u sshd -n 100
sudo ss -lntp | grep ':22'
```

Check host/IP, route, firewall/security group, username, key, file
permissions, `authorized_keys`, sshd config and authentication logs.

## 49. How do you inspect firewall rules?

``` bash
sudo ufw status verbose
sudo firewall-cmd --list-all
sudo nft list ruleset
sudo iptables -S
```

The active firewall tool depends on distribution. Avoid changing remote
firewall rules without a rollback or console path.

## 50. How do you troubleshoot packet loss or high latency?

``` bash
ping -c 20 <destination>
traceroute <destination>
mtr -rw <destination>
ip -s link
ss -s
```

Inspect interface errors/drops, routing, congestion, MTU, DNS and
destination health. ICMP loss alone does not prove application packet
loss; devices may rate-limit ICMP.

------------------------------------------------------------------------

# 5. Linux Logs and Troubleshooting

## 51. Where are Linux logs stored?

Common locations: `/var/log/`; systemd journal via `journalctl`;
`/var/log/syslog` on many Debian/Ubuntu systems; `/var/log/messages` on
many RHEL-family systems; `/var/log/auth.log` or `/var/log/secure` for
authentication depending on distribution.

## 52. How do you check latest system logs?

``` bash
sudo journalctl -n 100
sudo journalctl -f
sudo tail -f /var/log/syslog
```

## 53. How do you investigate unexpected reboot?

``` bash
last -x | head -20
uptime
who -b
journalctl --list-boots
sudo journalctl -b -1 -e
```

Look for kernel panic, OOM, watchdog, cloud maintenance, power loss or
administrator reboot. A hard crash may not leave a final log.

## 54. How do you check logs for a service?

``` bash
sudo journalctl -u nginx
sudo journalctl -u nginx --since "30 minutes ago"
sudo journalctl -u nginx -f
```

## 55. How do you monitor a log continuously?

``` bash
tail -f /var/log/app.log
tail -F /var/log/app.log
```

`-F` retries when a file is rotated or recreated.

## 56. How do you search errors in large logs?

``` bash
grep -i "error" /var/log/app.log
grep -inE "error|failed|exception|timeout" /var/log/app.log
zgrep -i "error" /var/log/app.log*.gz
```

Correlate timestamps and request IDs.

## 57. What is journalctl?

It queries systemd's journal:

``` bash
journalctl -b
journalctl -k
journalctl -u docker
journalctl --since today
journalctl -p err
```

`-b` is current boot, `-k` kernel messages and `-p err` error priority.

## 58. Disk is filling because of logs. What do you do?

``` bash
sudo journalctl --disk-usage
sudo du -xhd1 /var/log | sort -h
```

Apply approved retention, configure logrotate, fix excessive verbosity
and ship logs centrally if required. Never blindly delete active logs.

## 59. How do you configure log rotation?

Inspect `/etc/logrotate.conf` and `/etc/logrotate.d/`. Example:

``` conf
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
}
```

`copytruncate` can lose lines during rotation; prefer
application-supported reopen where possible. Test:

``` bash
sudo logrotate -d /etc/logrotate.conf
```

## 60. How do you investigate repeated application crashes?

``` bash
systemctl status <service>
journalctl -u <service> --since "2 hours ago"
journalctl -k | grep -i oom
```

Check exit status, OOM events, resource limits, config/secrets,
dependencies, recent deployments and crash timestamps. Reproduce safely
outside production.

------------------------------------------------------------------------

# 6. Users, Groups and Permissions

## 61. How do you create a user?

``` bash
sudo useradd -m -s /bin/bash alice
sudo passwd alice
id alice
```

On Ubuntu/Debian, `adduser alice` is an interactive helper.

## 62. How do you create a group and add a user?

``` bash
sudo groupadd developers
sudo usermod -aG developers alice
id alice
```

`-aG` appends supplementary groups. Without `-a`, existing supplementary
groups may be replaced.

## 63. User cannot access a file. How do you troubleshoot?

``` bash
namei -l /path/to/file
ls -l /path/to/file
id alice
getfacl /path/to/file
```

Check every parent directory, owner/group, permissions, ACLs, mount
options and SELinux/AppArmor denials.

## 64. Difference between chmod and chown?

`chmod` changes permission bits; `chown` changes owner/group.

``` bash
sudo chmod 640 file.txt
sudo chown alice:developers file.txt
```

## 65. Explain read, write and execute.

For files: read views contents, write modifies contents, execute runs
the file. For directories: read lists names, write
creates/deletes/renames entries (normally with execute), execute permits
traversal/search.

## 66. Explain 755, 644 and 700.

755 = owner `rwx`, group/others `r-x`; 644 = owner `rw-`, group/others
`r--`; 700 = owner `rwx`, group/others no access.

## 67. What is sudo? How do you grant sudo access?

`sudo` runs permitted commands with elevated privileges. Common groups:

``` bash
sudo usermod -aG sudo alice   # Ubuntu/Debian
sudo usermod -aG wheel alice # RHEL family
sudo visudo
```

Use `visudo` to validate sudoers syntax and grant least privilege.

## 68. How do you troubleshoot SSH permission denied?

Check username, key, `authorized_keys`, ownership, home and `.ssh`
permissions, sshd config and auth logs:

``` bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
sudo journalctl -u sshd -n 100
ssh -vvv user@host
```

## 69. Hard link vs symbolic link?

A hard link is another directory entry to the same inode; it normally
cannot cross filesystems and is generally not used for directories. A
symbolic link stores a path, can cross filesystems and can become
dangling.

``` bash
ln original.txt hardlink.txt
ln -s /path/original.txt symlink.txt
```

## 70. Purpose of passwd, shadow and group?

`/etc/passwd` stores account metadata; `/etc/shadow` stores password
hashes and aging data with restricted access; `/etc/group` defines
groups and membership.

------------------------------------------------------------------------

# 7. Boot and System Troubleshooting

## 71. Linux server is not booting. How do you troubleshoot?

Use cloud serial console, recovery console or rescue mode. Inspect boot
messages, filesystem errors, `/etc/fstab`, GRUB/kernel, root volume
health and recent changes. Take a snapshot before repair when possible.

## 72. Server is stuck during boot. What do you check?

Use console and emergency/rescue mode. Common causes: failed mount,
filesystem check, broken initramfs, driver issue or service dependency
timeout.

``` bash
journalctl -xb
systemctl --failed
```

## 73. What is GRUB?

GRUB is a bootloader that loads the Linux kernel and initramfs and
offers boot entries. Broken GRUB configuration or missing boot files can
prevent startup.

## 74. Explain Linux boot process.

Firmware BIOS/UEFI initializes hardware; bootloader loads kernel and
initramfs; kernel initializes hardware and mounts initial root; init
system (often systemd) starts services and targets; system reaches its
configured operating state.

## 75. How do you check uptime and last reboot?

``` bash
uptime
who -b
last reboot | head
```

## 76. Filesystem fails to mount at boot. How do you troubleshoot?

``` bash
systemctl --failed
journalctl -xb
sudo findmnt --verify
lsblk -f
sudo blkid
```

Check UUID, filesystem type, device availability, mount point and
options. Correct the entry from rescue mode if necessary.

## 77. What is fsck? When do you use it?

`fsck` checks/repairs supported filesystems. Run only on an unmounted
filesystem or in the filesystem's documented safe mode. Never run repair
commands blindly on a mounted production filesystem. XFS has specific
tools such as `xfs_repair`, normally used unmounted.

## 78. Difference between reboot and shutdown?

`reboot` restarts the OS; `shutdown` can halt or power off and can
schedule an action:

``` bash
sudo reboot
sudo shutdown -h now
sudo shutdown -r +5
```

Follow maintenance/change procedures first.

------------------------------------------------------------------------

# 8. File and Directory Management

## 79. Find files larger than 1 GB.

``` bash
sudo find / -xdev -type f -size +1G -print 2>/dev/null
```

## 80. Find files modified in the last 24 hours.

``` bash
find /var/log -type f -mmin -1440 -print
find /var/log -type f -mtime -1 -print
```

`-mmin` counts minutes; `-mtime` uses rounded 24-hour periods.

## 81. Search for a word in multiple files.

``` bash
grep -Rni --include='*.log' 'timeout' /var/log/
```

## 82. Compress and extract archives.

``` bash
tar -czf backup.tar.gz /path/to/dir
tar -xzf backup.tar.gz -C /restore/path
tar -tf backup.tar.gz
zip -r backup.zip /path/to/dir
unzip backup.zip -d /restore/path
```

Inspect untrusted archives before extraction.

## 83. Copy files between Linux servers.

``` bash
scp file.txt user@server:/tmp/
scp -r ./directory user@server:/tmp/
rsync -avz ./directory/ user@server:/data/directory/
```

Use SSH keys and verify destination space, owner and permissions.

## 84. Difference between cp, mv and rsync?

`cp` copies; `mv` moves/renames; `rsync` efficiently synchronizes
changes and supports remote transfer.

``` bash
rsync -av --dry-run source/ destination/
```

Review a dry run before using destructive `--delete`.

## 85. How do you delete old files automatically?

Preview:

``` bash
find /data/archive -type f -mtime +30 -print
```

After confirming retention:

``` bash
find /data/archive -type f -mtime +30 -name '*.log.gz' -delete
```

Schedule with cron or a systemd timer and log execution.

## 86. How do you check file type and size?

``` bash
file app.bin
stat app.bin
ls -lh app.bin
du -sh directory/
```

## 87. What happens if you delete a file still used by a process?

The directory entry disappears, but storage is not freed until the
process closes the file descriptor.

``` bash
sudo lsof +L1
```

Identify the owning service and safely reload/restart it. Do not kill
unknown processes.

------------------------------------------------------------------------

# 9. Package Management and Kernel

## 88. How do you install, update and remove packages?

Ubuntu/Debian:

``` bash
sudo apt update
sudo apt install nginx
sudo apt upgrade
sudo apt remove nginx
```

RHEL family:

``` bash
sudo dnf install nginx
sudo dnf update
sudo dnf remove nginx
```

## 89. Difference between apt, yum and dnf?

`apt` is common on Debian/Ubuntu. `yum` was used on older RHEL-family
systems; `dnf` is its modern successor on current RHEL-family releases.
They resolve dependencies and manage repositories/packages.

## 90. How do you check Linux distribution and kernel?

``` bash
cat /etc/os-release
uname -r
uname -a
hostnamectl
```

## 91. How do you upgrade the kernel?

Use the distribution's supported repositories and change process. Review
compatibility, release notes, backup and maintenance window; install
approved kernel package and reboot when required. Verify with
`uname -r`. Ensure a recovery kernel/console path exists.

## 92. How do you list installed packages?

``` bash
dpkg -l                 # Debian/Ubuntu
apt list --installed
rpm -qa                 # RHEL family
dnf list installed
```

## 93. Package installation fails. What do you check?

Check DNS/network, repository configuration, package locks, disk space,
GPG keys and dependency conflicts:

``` bash
df -h
sudo apt update
sudo apt --fix-broken install
sudo dnf makecache
```

Use the correct package manager and inspect its error output before
repair.

------------------------------------------------------------------------

# 10. Automation and Scheduling

## 94. What is cron? How do you schedule a task?

Cron runs commands on a schedule:

``` bash
crontab -e
crontab -l
```

Run a script daily at 2:30 AM:

``` cron
30 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

Use absolute paths, correct permissions and explicit output redirection.

## 95. Cron job is not executing. How do you troubleshoot?

``` bash
crontab -l
systemctl status cron
systemctl status crond
grep CRON /var/log/syslog
```

Check script permissions, absolute paths, environment variables, shell,
timezone, service status and logs. Cron has a smaller environment than
an interactive shell.

## 96. How do you check cron logs?

``` bash
grep CRON /var/log/syslog
grep CRON /var/log/cron
journalctl -u cron
journalctl -u crond
```

The correct service/log location varies by distribution.

## 97. How do you run a script after reboot?

A systemd service is often more controllable than cron `@reboot`.
Example `/etc/systemd/system/startup-task.service`:

``` ini
[Unit]
Description=Startup task
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/startup.sh

[Install]
WantedBy=multi-user.target
```

Enable and test:

``` bash
sudo systemctl daemon-reload
sudo systemctl enable startup-task.service
sudo systemctl start startup-task.service
sudo systemctl status startup-task.service
```

## 98. How do you schedule log cleanup?

Prefer logrotate for log rotation. For approved archive cleanup, create
a script that previews the exact directory/pattern, enforces retention
and logs actions; schedule it with cron or systemd timer. Test manually
before enabling.

## 99. Difference between cron and systemd timers?

Cron is simple time-based scheduling. Systemd timers integrate with
service units, dependencies, journal logs and missed-run handling
options. Choose based on operational needs.

## 100. Write a Bash script to alert when disk usage exceeds 80%.

``` bash
#!/usr/bin/env bash
set -euo pipefail
THRESHOLD=80

df -P -x tmpfs -x devtmpfs | awk -v threshold="$THRESHOLD" '
NR > 1 {
  usage=$5
  gsub("%", "", usage)
  if (usage >= threshold) {
    printf "WARNING: %s is %s%% full (mount: %s)\\n", $1, usage, $6
  }
}'
```

Save as `disk-check.sh`, then:

``` bash
chmod +x disk-check.sh
./disk-check.sh
```

For production, integrate with monitoring/alerting and avoid hardcoding
credentials.

------------------------------------------------------------------------

# 11. SSH, Security and Access Management

## 101. How does SSH authentication work?

SSH creates an encrypted connection. With public-key authentication, the
client proves it owns the private key; the server validates against the
installed public key. Keep the private key protected on the client.

## 102. How do you configure passwordless SSH?

On the client:

``` bash
ssh-keygen -t ed25519
ssh-copy-id user@server
ssh user@server
```

If `ssh-copy-id` is unavailable, securely append the public key to
remote `~/.ssh/authorized_keys`. Never copy the private key to the
server.

## 103. Public key vs private key?

The public key is installed on servers and can be shared. The private
key stays secret on the client and proves identity. Protect it with file
permissions and a passphrase where appropriate.

## 104. How do you change the default SSH port?

Edit the SSH daemon configuration (commonly `/etc/ssh/sshd_config`),
validate, allow the new port in host/cloud firewall, and reload while
keeping an existing session open:

``` bash
sudo sshd -t
sudo systemctl reload sshd
sudo ss -lntp
```

Changing port is not a substitute for key authentication and access
controls.

## 105. SSH connection times out. What do you check?

Timeout commonly indicates network reachability/filtering. Check
host/IP, route, VPN/bastion, security group, NACL return traffic, host
firewall, SSH daemon and port:

``` bash
nc -vz <host> 22
ssh -vvv user@<host>
```

## 106. How do you identify failed login attempts?

``` bash
sudo journalctl -u sshd
sudo grep -i 'failed password' /var/log/auth.log
sudo grep -i 'failed password' /var/log/secure
lastb
```

Locations vary. Protect logs and follow incident response policy.

## 107. How do you see logged-in users?

``` bash
who
w
users
last
```

## 108. How do you secure a Linux server?

Patch supported packages; use SSH keys and disable root/password SSH
login where policy permits; apply least privilege; restrict inbound
traffic; use host firewall and SELinux/AppArmor; protect secrets in a
secrets manager; monitor authentication and configuration changes; back
up data and test recovery.

## 109. What is SELinux? How do you troubleshoot denials?

SELinux is mandatory access control, commonly used on RHEL-family
distributions.

``` bash
getenforce
sudo ausearch -m AVC -ts recent
sudo journalctl | grep -i avc
```

Inspect labels/policy. `restorecon` can correct labels. Do not disable
SELinux as the first response; find the denied action and correct
policy/label.

## 110. Difference between SELinux and firewall?

SELinux controls what processes/users may access (mandatory access
control). A firewall controls network traffic entering, leaving or
passing through the host. They are complementary.

------------------------------------------------------------------------

# 12. DevOps and Cloud-Based Linux Scenarios

## 111. EC2 is running but SSH is unavailable. How do you troubleshoot?

1.  Verify instance state, system status checks and correct IP.
2.  Check subnet route table, internet gateway/NAT path, VPN or bastion.
3.  Check security group source/port 22 and NACL return traffic.
4.  Check host firewall and `sshd`.
5.  Verify username, key pair, key permissions and `authorized_keys`.
6.  If SSH is unavailable, use configured SSM Session Manager, EC2
    serial console or a rescue workflow.

On the instance:

``` bash
sudo systemctl status sshd
sudo ss -lntp | grep ':22'
sudo journalctl -u sshd -n 100
```

## 112. EBS was increased from 20 GB to 50 GB but Linux still shows 20 GB. Why?

Cloud block device, partition, LVM and filesystem are separate layers.
Inspect:

``` bash
lsblk
sudo fdisk -l
df -hT
```

Grow the partition if present, then the filesystem (`resize2fs` for ext4
or `xfs_growfs` for XFS). For LVM, extend PV/VG/LV as appropriate.
Confirm the correct NVMe mapping.

## 113. New EBS volume is not visible in Linux. What do you check?

Verify attachment in AWS and instance mapping, then:

``` bash
lsblk
sudo dmesg | tail -50
sudo nvme list
```

Nitro instances commonly expose EBS as NVMe. Check device rescan and OS
visibility. Do not format until the new empty disk is positively
identified.

## 114. Application on Linux VM is not responding. How do you investigate?

``` bash
systemctl status <service>
journalctl -u <service> -n 100
ss -lntp
curl -v http://127.0.0.1:<port>/health
top
free -h
df -h
```

Check process, port, local health, resources, logs, reverse proxy,
firewall, DNS, load balancer and dependencies. Compare with last known
good deployment.

## 115. Docker container consumes all host disk. How do you troubleshoot?

``` bash
df -h
docker system df
docker ps -a --size
sudo du -xhd1 /var/lib/docker | sort -h
```

Inspect logs, image layers, writable layers and volumes. Configure log
rotation and retention. Do not manually delete files inside
`/var/lib/docker`; use Docker-supported cleanup after impact review.

## 116. Docker images/containers consume too much space. How do you clean safely?

Inspect:

``` bash
docker system df -v
docker ps -a
docker images
docker volume ls
```

Potential cleanup:

``` bash
docker image prune
docker container prune
docker builder prune
```

`docker system prune` removes unused resources; adding `--volumes` can
delete unused volumes and data. Inspect dependencies and volume contents
first.

## 117. Kubernetes node reports DiskPressure. How do you troubleshoot?

``` bash
kubectl describe node <node>
kubectl get events -A --sort-by=.lastTimestamp
```

On the node:

``` bash
df -h
df -ih
sudo du -xhd1 /var/lib /var/log 2>/dev/null | sort -h
```

Inspect images, writable layers, container logs, `emptyDir`, kubelet
garbage collection and ephemeral-storage requests/limits. Use supported
runtime/kubelet cleanup; do not manually delete runtime metadata.

## 118. Linux memory is exhausted and Kubernetes pods are OOMKilled. How do you investigate?

``` bash
kubectl describe pod <pod> -n <namespace>
kubectl get pod <pod> -n <namespace> -o yaml
kubectl top pod -n <namespace>
kubectl top node
```

Check termination reason/exit code, requests/limits, node pressure and
kernel OOM logs. A container can exceed its memory limit and be
OOMKilled even if the node has some free memory. Tune requests/limits
from measured usage and investigate application leaks/spikes.

## 119. How do you send Linux metrics to Prometheus?

Install Node Exporter on the host. It exposes host metrics, commonly on
port 9100. Configure Prometheus:

``` yaml
scrape_configs:
  - job_name: linux-nodes
    static_configs:
      - targets:
          - '10.0.1.10:9100'
```

Restrict access to the monitoring network; do not expose the exporter
publicly. Confirm the target is up and alert on meaningful symptoms/SLOs
rather than every raw metric.

## 120. How do you automate Linux health checks using Bash?

``` bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== Host ==="
hostname
uptime

echo "=== Disk ==="
df -hT

echo "=== Memory ==="
free -h

echo "=== Failed services ==="
systemctl --failed --no-pager || true

echo "=== Listening TCP ports ==="
sudo ss -lntp
```

Save as `health-check.sh`:

``` bash
chmod +x health-check.sh
./health-check.sh
```

For production, add thresholds, structured output, error handling,
centralized logs and monitoring integration. Do not print secrets or
sensitive environment variables.

------------------------------------------------------------------------

# 13. Quick Command Cheat Sheet

  Task                    Command
  ----------------------- -----------------------------------------------
  Filesystem usage        `df -hT`
  Inode usage             `df -ih`
  Disk/partition layout   `lsblk -f`
  Largest directories     `sudo du -xhd1 /path \| sort -h`
  Large files             `find /path -type f -size +1G -print`
  Deleted-open files      `sudo lsof +L1`
  LVM overview            `sudo pvs; sudo vgs; sudo lvs`
  CPU                     `top`, `ps aux --sort=-%cpu`
  Memory                  `free -h`, `vmstat 1 5`
  Disk I/O                `iostat -xz 1 5`
  Service status          `systemctl status <service>`
  Service logs            `journalctl -u <service> -n 100`
  Listening ports         `sudo ss -lntup`
  IP/routes               `ip addr`, `ip route`
  DNS                     `getent hosts example.com`, `dig example.com`
  HTTP request            `curl -v https://example.com`
  Firewall                `ufw status`, `nft list ruleset`
  Logged-in users         `who`, `w`
  OS/kernel               `cat /etc/os-release`, `uname -r`
  Reboot history          `last -x`, `who -b`
  Cron                    `crontab -l`
  SSH debug               `ssh -vvv user@host`

Some commands (`iostat`, `pidstat`, `dig`, `lsof`, `nc`, `mtr`) may
require installation using the distribution's package manager.

# 14. Interview Troubleshooting Framework

When given a scenario, structure your answer:

1.  **Clarify impact:** One application or whole host? Production or
    test? When did it start?
2.  **Check symptoms:** Use `df`, `free`, `top`, `systemctl`, `ss`, and
    logs.
3.  **Narrow the layer:** Application, process, OS, filesystem, network,
    cloud or dependency.
4.  **Collect evidence:** Logs, metrics, timestamps, process details and
    recent changes.
5.  **Mitigate safely:** Restore service without risking data or causing
    unnecessary downtime.
6.  **Fix root cause:** Capacity, configuration, code, permissions,
    routing or limits.
7.  **Verify:** Re-run checks and confirm application health.
8.  **Prevent recurrence:** Monitoring, retention, capacity planning,
    automation and runbooks.

## Example: Disk usage is 100% --- interview-ready answer

"I would first identify the full filesystem using `df -hT` and check
inode usage with `df -ih`. Then I would find the largest directories
using `du -xhd1` and locate large files with `find`. I would also check
`lsof +L1` for deleted files still held open by a process. Once I
identify the cause, I would apply a safe cleanup/retention fix. If
capacity is insufficient, I would expand the cloud volume, grow the
partition or LVM layer if present, and then grow the filesystem using
the correct tool for ext4 or XFS. Finally, I would verify with `df -hT`,
confirm application health, and add monitoring and retention to prevent
recurrence."

## Critical safety reminders

-   Confirm the target disk using `lsblk -f` and `blkid` before
    formatting or resizing.
-   `mkfs` creates a filesystem and can destroy existing data.
-   Do not run `fsck` on a mounted filesystem.
-   Do not blindly delete files under `/var/lib`, `/var/log`, Docker
    storage or application data.
-   Prefer graceful service shutdown and SIGTERM before SIGKILL.
-   Back up configuration before editing it.
-   Validate `/etc/fstab` using `findmnt --verify` and `mount -a` before
    reboot.
-   Keep a recovery path when changing SSH or firewall settings.
-   Follow production change management, backup and maintenance-window
    procedures.

**Recommended study order:** Disk/filesystem → CPU/memory →
processes/services → networking/SSH → logs → permissions → boot →
automation → cloud/DevOps scenarios.

Practice destructive or storage-changing operations in a disposable
Linux VM before using them on production systems.
