
# Linux Commands Cheat Sheet

A practical collection of Linux commands for Linux Administration, IT Support, Networking, Cybersecurity, VAPT, and SOC Analysts.

## 1. Basic Linux Commands

| Command | Description |
|---|---|
| `pwd` | Display current working directory |
| `ls` | List files and directories |
| `ls -l` | Display detailed file information |
| `ls -la` | Display all files including hidden files |
| `ls -lh` | Display file sizes in human-readable format |
| `cd` | Change directory |
| `cd ..` | Go to parent directory |
| `cd ~` | Go to home directory |
| `clear` | Clear terminal screen |
| `whoami` | Display current username |
| `hostname` | Display system hostname |
| `uname -a` | Display kernel and system information |
| `date` | Display current date and time |
| `history` | Display command history |
| `man ls` | Open command manual |
| `command --help` | Display command help |

## 2. File and Directory Management

| Command | Description |
|---|---|
| `touch file.txt` | Create an empty file |
| `mkdir test` | Create a directory |
| `mkdir -p a/b/c` | Create nested directories |
| `rmdir test` | Remove an empty directory |
| `rm file.txt` | Delete a file |
| `rm -r folder` | Remove directory recursively |
| `cp file.txt backup.txt` | Copy a file |
| `cp -r folder backup` | Copy a directory |
| `mv old.txt new.txt` | Move or rename a file |
| `file filename` | Identify file type |
| `stat file.txt` | Display file metadata |
| `ln -s target link` | Create symbolic link |

## 3. Reading Files

| Command | Description |
|---|---|
| `cat file.txt` | Display file contents |
| `less file.txt` | Read file page by page |
| `more file.txt` | Display file contents page by page |
| `head file.txt` | Display first 10 lines |
| `head -n 20 file.txt` | Display first 20 lines |
| `tail file.txt` | Display last 10 lines |
| `tail -n 20 file.txt` | Display last 20 lines |
| `tail -f file.log` | Monitor live log updates |
| `nl file.txt` | Display numbered lines |

## 4. File Permissions

| Command | Description |
|---|---|
| `ls -l` | Check file permissions |
| `chmod 755 file.sh` | Set permissions |
| `chmod 644 file.txt` | Set read/write permissions |
| `chmod +x script.sh` | Add execute permission |
| `chmod -x script.sh` | Remove execute permission |
| `chown user file.txt` | Change file owner |
| `chown user:group file.txt` | Change owner and group |
| `chgrp group file.txt` | Change group ownership |
| `umask` | Display default permission mask |

Permission examples:

- 7 = Read + Write + Execute
- 6 = Read + Write
- 5 = Read + Execute
- 4 = Read only
- 0 = No permission

Example:

```bash
chmod 755 script.sh
```

## 5. User and Group Management

| Command | Description |
|---|---|
| `whoami` | Current username |
| `id` | Display user and group IDs |
| `who` | Display logged-in users |
| `w` | Display logged-in users and activity |
| `users` | Display logged-in usernames |
| `sudo command` | Execute command with elevated privileges |
| `su username` | Switch user |
| `useradd username` | Create a user |
| `adduser username` | Create user (interactive on Debian-based systems) |
| `passwd username` | Set or change password |
| `usermod -aG group username` | Add user to a group |
| `userdel username` | Delete a user |
| `groupadd groupname` | Create a group |
| `groupdel groupname` | Delete a group |
| `getent passwd` | List user account database entries |
| `getent group` | List group database entries |

## 6. Process Management

| Command | Description |
|---|---|
| `ps` | Display processes |
| `ps aux` | Display all running processes |
| `ps -ef` | Display process details |
| `top` | Real-time process monitoring |
| `htop` | Interactive process monitoring |
| `pgrep process` | Find process ID |
| `pidof process` | Display process ID |
| `kill PID` | Send termination signal |
| `kill -9 PID` | Forcefully terminate process |
| `pkill process` | Terminate processes by name |
| `jobs` | Display background jobs |
| `bg` | Resume job in background |
| `fg` | Bring job to foreground |
| `nice` | Start process with priority |
| `renice` | Change process priority |

## 7. System Monitoring Commands

| Command | Description |
|---|---|
| `free -h` | Display RAM usage |
| `df -h` | Display disk space |
| `du -sh folder` | Display folder size |
| `uptime` | Display system uptime |
| `lscpu` | Display CPU information |
| `lsmem` | Display memory information |
| `lsblk` | Display block devices |
| `lspci` | Display PCI devices |
| `lsusb` | Display USB devices |
| `dmesg` | Display kernel messages |
| `vmstat` | Display system performance statistics |
| `iostat` | Display CPU and disk statistics |

## 8. Networking Commands

| Command | Description |
|---|---|
| `ip addr` | Display IP addresses |
| `ip link` | Display network interfaces |
| `ip route` | Display routing table |
| `ip neigh` | Display neighbor/ARP information |
| `ping 8.8.8.8` | Test connectivity |
| `traceroute google.com` | Trace network route |
| `tracepath google.com` | Trace network path |
| `ss -tulnp` | Display listening TCP/UDP sockets |
| `ss -ant` | Display TCP connections |
| `netstat -tulnp` | Display listening ports (if installed) |
| `nslookup google.com` | DNS lookup |
| `dig google.com` | Detailed DNS lookup |
| `curl https://example.com` | Make HTTP request |
| `wget https://example.com/file` | Download a file |
| `hostname -I` | Display IP addresses |
| `ip neigh show` | Display neighbor table |

## 9. Disk and Partition Management

| Command | Description |
|---|---|
| `lsblk` | List block devices |
| `blkid` | Display filesystem UUID and type |
| `fdisk -l` | List disk partitions |
| `parted -l` | Display partition information |
| `df -h` | Check disk usage |
| `du -sh *` | Check directory sizes |
| `mount` | Display mounted filesystems |
| `findmnt` | Display mount information |
| `sudo mount /dev/sdb1 /mnt` | Mount a partition |
| `sudo umount /mnt` | Unmount a partition |
| `fsck` | Check filesystem consistency |

Warning: Formatting, partitioning, and filesystem repair operations can cause data loss. Verify the target device and backup important data first.

## 10. Package Management

### Debian / Ubuntu / Kali Linux

| Command | Description |
|---|---|
| `sudo apt update` | Update package lists |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install nmap` | Install a package |
| `sudo apt remove nmap` | Remove a package |
| `sudo apt purge nmap` | Remove package and configuration |
| `sudo apt autoremove` | Remove unused dependencies |
| `dpkg -l` | List installed packages |
| `apt search nmap` | Search for packages |

### Red Hat / Fedora

| Command | Description |
|---|---|
| `sudo dnf check-update` | Check available updates |
| `sudo dnf upgrade` | Upgrade packages |
| `sudo dnf install nmap` | Install a package |
| `sudo dnf remove nmap` | Remove a package |
| `rpm -qa` | List installed RPM packages |

## 11. Service Management

| Command | Description |
|---|---|
| `systemctl status ssh` | Check service status |
| `sudo systemctl start ssh` | Start a service |
| `sudo systemctl stop ssh` | Stop a service |
| `sudo systemctl restart ssh` | Restart a service |
| `sudo systemctl enable ssh` | Enable service at boot |
| `sudo systemctl disable ssh` | Disable service at boot |
| `systemctl list-units --type=service` | List active services |
| `systemctl list-unit-files --type=service` | List service unit files |

## 12. SSH and Remote Access

| Command | Description |
|---|---|
| `ssh user@192.168.1.10` | Connect to remote system |
| `ssh -p 2222 user@host` | Connect using custom port |
| `scp file.txt user@host:/tmp/` | Copy file to remote system |
| `scp user@host:/tmp/file.txt .` | Copy remote file locally |
| `ssh-keygen` | Generate SSH key pair |
| `ssh-copy-id user@host` | Install public key on remote host |
| `ssh -v user@host` | Debug SSH connection |

## 13. Log Analysis Commands

| Command | Description |
|---|---|
| `journalctl` | Display system logs |
| `journalctl -xe` | Display recent detailed logs |
| `journalctl -f` | Monitor live logs |
| `journalctl -u ssh` | Display SSH service logs |
| `dmesg` | Display kernel logs |
| `tail -f /var/log/syslog` | Monitor syslog (if present) |
| `tail -f /var/log/auth.log` | Monitor authentication logs (Debian-based) |
| `tail -f /var/log/secure` | Monitor authentication logs (RHEL-based) |
| `grep "Failed" /var/log/auth.log` | Search failed authentication entries |
| `last` | Display login history |
| `lastb` | Display failed login history (if available) |
| `lastlog` | Display last login information |

## 14. Text Processing Commands

| Command | Description |
|---|---|
| `grep "error" file.log` | Search for a pattern |
| `grep -i "error" file.log` | Case-insensitive search |
| `grep -r "password" /path` | Recursive text search |
| `sort file.txt` | Sort lines |
| `uniq file.txt` | Remove adjacent duplicate lines |
| `wc -l file.txt` | Count lines |
| `wc -w file.txt` | Count words |
| `cut -d: -f1 /etc/passwd` | Extract first field |
| `awk '{print $1}' file.txt` | Extract first column |
| `sed 's/old/new/g' file.txt` | Replace text |
| `tee output.txt` | Write output to file and terminal |

## 15. File Searching Commands

| Command | Description |
|---|---|
| `find / -name file.txt` | Search for a file |
| `find /home -type f` | Find regular files |
| `find /home -type d` | Find directories |
| `find /var/log -name "*.log"` | Find log files |
| `find /tmp -type f -mtime -1` | Find files modified within one day |
| `locate file.txt` | Search using locate database |
| `which python3` | Find executable path |
| `whereis bash` | Locate binary, source and manual |

## 16. Cron Jobs and Scheduling

| Command | Description |
|---|---|
| `crontab -l` | List current user's cron jobs |
| `crontab -e` | Edit cron jobs |
| `crontab -r` | Remove current user's cron jobs |
| `at 10:00` | Schedule a one-time job (if installed) |
| `systemctl list-timers` | List systemd timers |

## 17. Linux Security Commands

| Command | Description |
|---|---|
| `sudo ufw status` | Check UFW firewall status |
| `sudo ufw enable` | Enable UFW firewall |
| `sudo ufw status numbered` | List numbered firewall rules |
| `getfacl file.txt` | Display ACL permissions |
| `setfacl -m u:user:r file.txt` | Set ACL permissions |
| `sudo ss -tulnp` | Inspect listening services |
| `sudo lsof -i -P -n` | Inspect network-related open files |
| `sudo fail2ban-client status` | Check Fail2ban status (if installed) |
| `sha256sum file.txt` | Calculate SHA-256 hash |
| `sudo visudo` | Safely edit sudoers configuration |

## 18. SOC Investigation Commands

### Identify Logged-in Users

```bash
who
w
last
```

### Investigate Running Processes

```bash
ps aux
top
pgrep -a ssh
```

### Check Network Connections

```bash
sudo ss -tulnp
sudo lsof -i -P -n
ip route
```

### Investigate Failed Login Attempts

```bash
sudo grep -i "failed" /var/log/auth.log
```

### Monitor Authentication Logs

```bash
sudo tail -f /var/log/auth.log
```

### Investigate Suspicious Files

```bash
find /tmp -type f -ls
find /home -type f -perm /6000 -ls
```

### Calculate File Hash

```bash
sha256sum suspicious_file
```

### Check Scheduled Tasks

```bash
crontab -l
ls -la /etc/cron*
systemctl list-timers
```

## 19. Important Linux Redirection Operators

| Operator | Description |
|---|---|
| `>` | Redirect output and overwrite file |
| `>>` | Append output to file |
| `<` | Read input from file |
| `2>` | Redirect standard error |
| `2>>` | Append standard error |
| `&>` | Redirect stdout and stderr (Bash) |
| `|` | Pipe output to another command |
| `&&` | Execute next command if previous succeeds |
| `||` | Execute next command if previous fails |

Examples:

```bash
ls -la > output.txt
echo "Hello" >> notes.txt
command 2> error.log
command1 | grep "error"
```

## 20. Important Linux Keyboard Shortcuts

| Shortcut | Description |
|---|---|
| `Ctrl + C` | Interrupt current process |
| `Ctrl + Z` | Suspend foreground process |
| `Ctrl + D` | Send EOF / exit shell |
| `Ctrl + L` | Clear terminal |
| `Ctrl + A` | Move to beginning of line |
| `Ctrl + E` | Move to end of line |
| `Tab` | Auto-complete command or path |
| `!!` | Repeat previous command |

## Important Notes

- Use `sudo` only when elevated privileges are required.
- Understand commands before executing them.
- Avoid running destructive commands on important filesystems.
- Do not expose passwords, private keys, or sensitive logs.
- Practice commands in a virtual machine or authorized lab.

## Learning Goal

Develop practical Linux skills for system administration, networking, cybersecurity, VAPT, and SOC L1 investigations.

**Author:** VikramXploit

**Category:** Linux | System Administration | Cybersecurity | SOC

