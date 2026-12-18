
# Windows CMD Useful Commands

A practical collection of Windows Command Prompt (CMD) commands for IT Support, Networking, System Administration, and Cybersecurity/SOC Analysts.

## 1. Basic CMD Commands

| Command | Description |
|---|---|
| `cls` | Clear CMD screen |
| `dir` | List files and folders |
| `cd` | Change directory |
| `cd ..` | Go to parent directory |
| `cd \` | Go to root directory |
| `mkdir test` | Create a new folder |
| `rmdir test` | Remove a folder |
| `del file.txt` | Delete a file |
| `copy` | Copy files |
| `move` | Move files |
| `ren` | Rename files |
| `tree` | Display folder structure |
| `whoami` | Display current username |
| `hostname` | Display computer name |
| `exit` | Close CMD |

## 2. Networking Commands

| Command | Description |
|---|---|
| `ipconfig` | Display IP configuration |
| `ipconfig /all` | Display detailed network configuration |
| `ipconfig /release` | Release IP address |
| `ipconfig /renew` | Renew IP address |
| `ipconfig /flushdns` | Clear DNS cache |
| `ping 8.8.8.8` | Test network connectivity |
| `tracert google.com` | Trace network route |
| `nslookup google.com` | Perform DNS lookup |
| `netstat -ano` | Display network connections and PIDs |
| `netstat -an` | Display connections and listening ports |
| `arp -a` | Display ARP table |
| `route print` | Display routing table |
| `getmac` | Display MAC address |
| `pathping google.com` | Analyze network path and packet loss |

## 3. System Information Commands

| Command | Description |
|---|---|
| `systeminfo` | Display system information |
| `ver` | Display Windows version |
| `winver` | Open Windows version information |
| `tasklist` | Display running processes |
| `tasklist /v` | Display detailed process information |
| `taskkill /PID 1234 /F` | Forcefully terminate a process |
| `driverquery` | Display installed drivers |
| `wmic cpu get name` | Display CPU name (legacy) |
| `echo %username%` | Display current username |
| `set` | Display environment variables |

## 4. Disk Management Commands

| Command | Description |
|---|---|
| `diskpart` | Open disk partition utility |
| `list disk` | List available disks (DiskPart) |
| `list volume` | List volumes (DiskPart) |
| `chkdsk C:` | Check disk errors |
| `chkdsk C: /f` | Fix filesystem errors |
| `sfc /scannow` | Scan and repair system files |
| `DISM /Online /Cleanup-Image /RestoreHealth` | Repair Windows image |
| `vol` | Display volume information |
| `fsutil volume diskfree C:` | Display available disk space |

**Warning:** DiskPart commands such as `clean` can destroy partition information. Use carefully.

## 5. User and Account Management

| Command | Description |
|---|---|
| `net user` | List local user accounts |
| `net user username` | Display user account details |
| `net user username *` | Change user password |
| `net localgroup` | List local groups |
| `net localgroup administrators` | Display local administrators |
| `whoami /all` | Display user privileges and groups |
| `query user` | Display logged-in sessions |
| `net accounts` | Display account policies |

## 6. Cybersecurity and SOC Commands

| Command | Description |
|---|---|
| `netstat -ano` | Investigate network connections |
| `tasklist /v` | Investigate running processes |
| `tasklist /svc` | Display services associated with processes |
| `netsh advfirewall show allprofiles` | Check Windows Firewall profiles |
| `netsh wlan show profiles` | List saved Wi-Fi profiles |
| `wevtutil el` | List Windows Event Logs |
| `wevtutil qe Security /c:10 /rd:true /f:text` | Display latest 10 Security events |
| `schtasks /query /fo LIST /v` | List scheduled tasks |
| `sc query` | Display service status |
| `sc query state= all` | Display all services |
| `auditpol /get /category:*` | Display audit policies |
| `net share` | Display shared folders |
| `openfiles /query` | Display open files (if enabled) |

## 7. Process Investigation

### Step 1: Check Active Connections

```cmd
netstat -ano
```

### Step 2: Identify Process Using PID

```cmd
tasklist /FI "PID eq 4520"
```

### Step 3: Display Detailed Process Information

```cmd
tasklist /v /FI "PID eq 4520"
```

### Step 4: Filter Established Connections

```cmd
netstat -ano | findstr ESTABLISHED
```

### Step 5: Filter Listening Ports

```cmd
netstat -ano | findstr LISTENING
```

## 8. Windows Event Log Investigation

### List Available Event Logs

```cmd
wevtutil el
```

### Display Latest Security Events

```cmd
wevtutil qe Security /c:10 /rd:true /f:text
```

### Display Latest System Events

```cmd
wevtutil qe System /c:10 /rd:true /f:text
```

### Display Latest Application Events

```cmd
wevtutil qe Application /c:10 /rd:true /f:text
```

## 9. CMD Shortcuts and Tricks

| Command | Description |
|---|---|
| `command /?` | Display command help |
| `doskey /history` | Display command history |
| `systeminfo > info.txt` | Save output to a file |
| `ipconfig /all > network.txt` | Save network information |
| `command1 && command2` | Run second command if first succeeds |
| `command1 \| command2` | Pass output to another command |
| `echo Hello` | Print text |
| `shutdown /s /t 60` | Shutdown after 60 seconds |
| `shutdown /r /t 0` | Restart immediately |
| `shutdown /a` | Abort scheduled shutdown |

## 10. Important CMD Commands for SOC L1

```cmd
whoami /all
ipconfig /all
netstat -ano
tasklist /v
net user
net localgroup administrators
wevtutil el
schtasks /query /fo LIST /v
sc query
netsh advfirewall show allprofiles
```

## 11. Practical SOC Investigation Workflow

1. Identify the logged-in user.
2. Check network configuration.
3. Investigate active network connections.
4. Identify suspicious process IDs.
5. Investigate running processes.
6. Review Windows Security event logs.
7. Check scheduled tasks.
8. Verify user privileges.
9. Review Windows Firewall status.

## Important Notes

- Run CMD as Administrator when elevated privileges are required.
- Understand every command before executing it.
- Avoid running destructive disk commands on important drives.
- Do not terminate unknown processes without investigation.
- Use these commands only on systems you own or are authorized to investigate.

## Learning Goal

Build practical knowledge of Windows administration, networking, troubleshooting, and SOC L1 investigation.

**Author:** VikramXploit

**Category:** Windows | Networking | Cybersecurity | SOC

