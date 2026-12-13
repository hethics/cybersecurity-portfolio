
# LAB-001: Linux and Cybersecurity Command Reference

## Document Information

| Field | Details |
| --- | --- |
| Project | LAB-001 |
| Document | Technical Command Reference |
| Author | hethics |
| Version | 1.0 |
| Platform | macOS and Ubuntu Server 24.04 LTS |
| Documentation Date | December 13, 2026 |
| Experience Level | Foundational |

## 1. Purpose

This document provides a reusable technical reference
for commands encountered and practiced during LAB-001.

The commands support:

- Linux system administration
- Infrastructure deployment
- Cryptographic integrity verification
- Network troubleshooting
- Remote administration
- Identity and access management
- Security configuration assessment
- Authentication log analysis
- Patch management
- Backup verification

The reference will expand as additional laboratory
projects are completed.

## 2. Command Execution Environments

Commands must be executed in the appropriate environment.

| Environment | Purpose |
| --- | --- |
| macOS Terminal | Physical host administration |
| Ubuntu Console | Direct virtual machine administration |
| Ubuntu SSH Session | Remote Linux administration |

### macOS Prompt

```text
user@MacBook-Pro ~ %
```

### Ubuntu Prompt

```text
labadmin@lab-ubuntu-01:~$
```

Terminal color does not identify the operating system.

Always verify the current environment before executing
administrative commands.

### Environment Identification

| Command | Purpose |
| --- | --- |
| `whoami` | Display effective username |
| `hostname` | Display system hostname |
| `uname -s` | Display operating system kernel name |
| `pwd` | Display current working directory |
| `echo "$SSH_CONNECTION"` | Display SSH connection information when available |

Linux reports `Linux` through uname.

macOS reports `Darwin`.

## 3. Command Safety Classification

| Classification | Meaning |
| --- | --- |
| Inspection | Reads system information |
| Network Test | Generates diagnostic network traffic |
| Configuration Change | Modifies files or system settings |
| Maintenance | Changes installed software or metadata |
| Lifecycle | Changes system power or session state |

Commands requiring sudo may have elevated privileges.

Never execute administrative commands without
understanding their purpose and potential impact.

---

## 4. macOS Workspace Management

Execution environment: macOS Terminal.

### Create Laboratory Directories

```bash
mkdir -p ~/Cybersecurity-Lab/{ISOs,VMs,Projects,Screenshots,Notes,Backups}
```

| Component | Meaning |
| --- | --- |
| mkdir | Create directories |
| -p | Create missing parent directories |
| ~ | Current user's home directory |
| {} | Shell brace expansion |

Classification: Configuration Change.

### Inspect Directory Contents

```bash
ls -lh ~/Cybersecurity-Lab/Backups/
```

| Option | Meaning |
| --- | --- |
| -l | Long listing format |
| -h | Human-readable sizes |

### Inspect a Directory Itself

```bash
ls -ld ~/Cybersecurity-Lab/Backups
```

The `-d` option displays the directory entry rather
than listing its contents.

### Inspect Available Storage

```bash
df -h "$HOME"
```

### Inspect Backup Disk Usage

```bash
du -sh ~/Cybersecurity-Lab/Backups/*.utm
```

| Command or Option | Meaning |
| --- | --- |
| df | Report filesystem capacity and availability |
| du | Estimate allocated file or directory space |
| -s | Summarize directory usage |
| -h | Display human-readable units |
| * | Shell wildcard |

Classification: Inspection.

### Rename a File Without Overwriting

```bash
mv -n \
"$HOME/Cybersecurity-Lab/Backups/LAB-UBUNTU-01-BASELINE-2026-12-12.utm.utm" \
"$HOME/Cybersecurity-Lab/Backups/LAB-UBUNTU-01-BASELINE-2026-12-12.utm"
```

The `-n` option prevents overwriting an existing
destination file.

This command was used during LAB-001 to correct
a duplicate filename extension.

Classification: Configuration Change.

---

## 5. Cryptographic Integrity Verification

Execution environment: macOS Terminal.

### Calculate a SHA-256 Hash

```bash
shasum -a 256 ubuntu-24.04.5-live-server-arm64.iso
```

| Component | Meaning |
| --- | --- |
| shasum | Calculate or verify cryptographic hashes |
| -a 256 | Select the SHA-256 algorithm |

SHA-256 generates a 256-bit digest, commonly represented
as 64 hexadecimal characters.

### Retrieve the Reference Checksum Manifest

From the installation media directory:

```bash
curl -fLO https://cdimage.ubuntu.com/ubuntu/releases/noble/release/SHA256SUMS
```

| Option | Meaning |
| --- | --- |
| -f | Report HTTP errors as failures |
| -L | Follow redirects |
| -O | Save using the remote filename |

Classification: Network access and file creation.

### Verify the Installation Image

```bash
grep 'ubuntu-24.04.5-live-server-arm64.iso' SHA256SUMS \
    | shasum -a 256 -c -
```

| Component | Meaning |
| --- | --- |
| grep | Search for matching text |
| pipe | Pass output into another command |
| -c | Verify checksums |
| - | Read input from standard input in this command |

Observed result:

```text
ubuntu-24.04.5-live-server-arm64.iso: OK
```

The installation image matched the published checksum.

The checksum manifest's digital signature was not
independently authenticated during LAB-001.

A matching hash establishes integrity relative to
the reference, not independent proof of authenticity.

---

## 6. Linux System Identification

Execution environment: Ubuntu Console or SSH session.

| Command | Purpose |
| --- | --- |
| `whoami` | Display effective username |
| `hostname` | Display hostname |
| `pwd` | Display working directory |
| `cat /etc/os-release` | Display OS release information |
| `uname -a` | Display detailed kernel and architecture information |
| `uname -r` | Display running kernel release |
| `uname -s` | Display kernel name |
| `uptime` | Display uptime and system load |
| `nproc` | Report processing units available to the current process |
| `free -h` | Display memory and swap usage |

### Observed LAB-001 Results

| Field | Result |
| --- | --- |
| Username | labadmin |
| Hostname | lab-ubuntu-01 |
| Distribution | Ubuntu 24.04.5 LTS |
| Kernel | 6.8.0-155-generic |
| Architecture | aarch64 |
| Available Processing Units | 2 |
| Usable Memory | Approximately 1.9 GiB |
| Swap Capacity | 2 GiB |

Classification: Inspection.

---

## 7. Linux Storage and LVM

### Inspect Block Devices

```bash
lsblk
```

Displays block devices, partitions and logical volumes.

### Inspect Filesystem Capacity

```bash
df -h
```

Displays mounted filesystem capacity and utilization.

### Inspect Logical Volume Management

```bash
sudo pvs
sudo vgs
sudo lvs
```

| Command | Purpose |
| --- | --- |
| pvs | Display LVM physical volumes |
| vgs | Display LVM volume groups |
| lvs | Display LVM logical volumes |

### Observed Storage Layout

| Component | Capacity |
| --- | --- |
| Virtual Disk | 30 GiB |
| EFI Partition | Approximately 1 GiB |
| Boot Partition | 2 GiB |
| LVM Physical Volume | Approximately 26.9 GiB |
| Root Logical Volume | Approximately 13.47 GiB |
| Free Volume Group Capacity | Approximately 13.47 GiB |

The logical volume was intentionally left unchanged
for future storage expansion exercises.

Classification: Inspection.

---

## 8. Network Configuration and Troubleshooting

Execution environment: Ubuntu.

### Inspect Network Interfaces

```bash
ip -br addr
```

The `-br` option requests brief output.

### Inspect Routing

```bash
ip route
```

Displays the IPv4 routing table, including the
default route.

### Inspect DNS Configuration

```bash
resolvectl status
```

Displays systemd-resolved configuration and
per-interface DNS information.

### Test Gateway Connectivity

```bash
ping -c 4 192.168.64.1
```

### Test External IP Connectivity

```bash
ping -c 4 1.1.1.1
```

The `-c 4` option limits each test to four packets.

Both tests recorded zero packet loss during LAB-001.

Classification: Network Test.

### Test Name Resolution

```bash
getent hosts ubuntu.com
```

Queries the system's configured host-name resolution
mechanisms.

### Test HTTPS Connectivity

```bash
curl -I https://ubuntu.com
```

The `-I` option requests HTTP response headers using
a HEAD request.

### Troubleshooting Sequence

| Step | Command | Diagnostic Purpose |
| --- | --- | --- |
| 1 | `ip -br addr` | Interface and IP configuration |
| 2 | `ip route` | Routing |
| 3 | `ping -c 4 192.168.64.1` | Local gateway reachability |
| 4 | `ping -c 4 1.1.1.1` | External IP reachability |
| 5 | `getent hosts ubuntu.com` | Name resolution |
| 6 | `curl -I https://ubuntu.com` | Application-layer connectivity |

Successful ping results do not establish that
every network service is accessible.

Similarly, failed ping results do not necessarily
indicate that a host is unavailable.

---

## 9. SSH Remote Administration

### Connect to Ubuntu

Execution environment: macOS Terminal.

```bash
ssh labadmin@192.168.64.2
```

The observed address was assigned through DHCP
and may change.

Verify the current IP address before reconnecting
if the connection fails.

### Enable Verbose Diagnostics

```bash
ssh -v labadmin@192.168.64.2
```

The `-v` option enables verbose SSH diagnostics.

### Verify SSH Host Identity

Execution environment: Ubuntu Console.

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

| Option | Meaning |
| --- | --- |
| -l | Display the key fingerprint |
| -f | Specify the key file |

This command reads the public host key.

It does not generate or modify keys.

The observed ED25519 fingerprint matched the
fingerprint presented by the SSH client.

### Inspect SSH Service Status

```bash
systemctl status ssh.service --no-pager
systemctl status ssh.socket --no-pager
```

Ubuntu used systemd socket activation.

The SSH socket could be listening even when
the corresponding service was initially inactive.

### Inspect Effective SSH Configuration

```bash
sudo sshd -T
```

The `-T` option displays effective server configuration
settings after parsing configuration files.

Connection-specific Match conditions require
additional context for complete evaluation.

### Filter Security-Relevant SSH Settings

```bash
sudo sshd -T | grep -E \
'^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|x11forwarding|allowtcpforwarding) '
```

The `-E` option enables extended regular expressions.

### Confirm an Established SSH Session

```bash
whoami
hostname
uname -s
echo "$SSH_CONNECTION"
```

Observed result:

```text
labadmin
lab-ubuntu-01
Linux
192.168.64.1 49154 192.168.64.2 22
```

The SSH_CONNECTION variable contains:

| Position | Meaning |
| --- | --- |
| 1 | Client IP address |
| 2 | Client source port |
| 3 | Server IP address |
| 4 | Server destination port |

### Disconnect From SSH

```bash
exit
```

This terminates the current shell session.

It does not shut down the Ubuntu server.

---

## 10. Network Socket Analysis

### Inspect Listening TCP Ports

```bash
sudo ss -tlnp
```

### Inspect TCP and UDP Listening or Bound Sockets

```bash
sudo ss -tulnp
```

| Option | Meaning |
| --- | --- |
| -t | TCP sockets |
| -u | UDP sockets |
| -l | Listening or applicable bound sockets |
| -n | Numeric addresses and ports |
| -p | Associated processes |

### Inspect Established TCP Connections

```bash
sudo ss -tnp state established
```

Classification: Inspection.

### Common Socket Bindings

| Address | Meaning |
| --- | --- |
| 0.0.0.0 | IPv4 wildcard binding |
| [::] | IPv6 wildcard binding |
| 127.0.0.1 | IPv4 loopback |
| 127.0.0.53 | Local DNS stub resolver |
| 127.0.0.54 | Local DNS proxy stub |
| fe80:: | IPv6 link-local address prefix |

### Ports Observed During LAB-001

| Port | Protocol | Function |
| --- | --- | --- |
| 22 | TCP | SSH |
| 53 | TCP/UDP | DNS |
| 68 | UDP | DHCPv4 Client |
| 546 | UDP | DHCPv6 Client |

A listening socket does not automatically indicate
a vulnerability or public internet accessibility.

---

## 11. Linux Service Administration

### Inspect Running Services

```bash
systemctl list-units --type=service \
    --state=running --no-pager
```

### Inspect Failed System Units

```bash
systemctl --failed --no-pager
```

### Inspect Service Status

```bash
systemctl status ssh.service --no-pager
```

| Component | Meaning |
| --- | --- |
| systemctl | Interact with the systemd manager |
| list-units | List loaded units |
| --type=service | Filter service units |
| --state=running | Filter running services |
| --failed | Filter failed units |
| --no-pager | Display output without a pager |

LAB-001 identified 18 running services and zero
failed units following maintenance.

Classification: Inspection.

---

## 12. Patch and Package Management

Execution environment: Ubuntu.

### Refresh Package Metadata

```bash
sudo apt update
```

Updates repository metadata without installing
available package upgrades.

Classification: Maintenance.

### List Available Package Upgrades

```bash
apt list --upgradable
```

Classification: Inspection.

### Simulate a Package Upgrade

```bash
sudo apt upgrade --simulate
```

Previews proposed package changes without
installing upgrades.

Classification: Inspection / Simulation.

### Install Available Package Upgrades

```bash
sudo apt upgrade
```

Classification: Maintenance.

Review the proposed package changes before
confirming installation.

### Inspect Package Database Consistency

```bash
sudo dpkg --audit
```

Checks for certain package installation and
database inconsistencies.

No output was reported during LAB-001.

### Check Package Dependencies

```bash
sudo apt-get check
```

Checks package dependency consistency.

No dependency problems were reported.

### Check Whether Ubuntu Requests a Reboot

```bash
if [ -f /var/run/reboot-required ]; then
    cat /var/run/reboot-required
else
    echo "No reboot required"
fi
```

| Component | Meaning |
| --- | --- |
| if | Start conditional statement |
| -f | Test for an existing regular file |
| then | Execute when the condition is true |
| else | Execute when the condition is false |
| fi | End conditional statement |

### Inspect Automatic Update Configuration

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Observed configuration:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Automatic updates were configured.

Scheduled execution was not independently tested.

### LAB-001 Patch Results

| Metric | Result |
| --- | --- |
| Packages Upgraded | 45 |
| New Packages | 0 |
| Removed Packages | 0 |
| Remaining Updates | 0 |
| Package Database Problems | None Reported |
| Dependency Problems | None Reported |

---

## 13. Identity and Access Management

### Inspect User Identity

```bash
id
```

Displays user ID, group ID and supplementary groups.

### Verify Administrative Privileges

```bash
sudo whoami
```

Observed result:

```text
root
```

This verifies that the invoked command runs
with root privileges through sudo.

### Inspect the Administrative Group

```bash
getent group sudo
```

Displays the sudo group record and listed members.

### Inspect Local Regular User Accounts

```bash
awk -F: '$3 >= 1000 && $3 < 60000 {
    print $1, $3, $6, $7
}' /etc/passwd
```

| Component | Meaning |
| --- | --- |
| awk | Text and field processing |
| -F: | Use colon as the field separator |
| $1 | Username |
| $3 | User ID |
| $6 | Home directory |
| $7 | Login shell |
| && | Logical AND |

The command selects a conventional UID range.

It is not a complete inventory of all possible
local or centrally managed identities.

### Observed Account Information

| Field | Value |
| --- | --- |
| Username | labadmin |
| UID | 1000 |
| Primary GID | 1000 |
| Administrative Group | sudo |
| Login Shell | /bin/bash |

Classification: Inspection.

---

## 14. Firewall and Access Control

### Inspect UFW

```bash
sudo ufw status verbose
```

Observed baseline result:

```text
Status: inactive
```

### Inspect nftables

```bash
sudo nft list ruleset
```

No nftables rules were returned.

The absence of these rules does not independently
establish that no other network filtering exists.

### Inspect AppArmor

```bash
sudo aa-status
```

Observed results:

| Metric | Result |
| --- | --- |
| Module | Loaded |
| Total Profiles | 117 |
| Enforce Mode | 23 |
| Complain Mode | 4 |
| Unconfined Mode | 90 |

The rsyslog process was operating under an
enforced AppArmor profile.

Classification: Inspection.

Firewall rules and AppArmor policies were not
modified during the baseline assessment.

---

## 15. Security Log Analysis

### Review Recent SSH Service Logs

```bash
sudo journalctl -u ssh.service -n 50 --no-pager
```

### Review SSH Logs From the Current Boot

```bash
sudo journalctl -b -u ssh.service -u ssh.socket -n 50 --no-pager
```

| Option | Meaning |
| --- | --- |
| -u | Filter by systemd unit |
| -n 50 | Display the most recent 50 matching entries |
| -b | Filter by system boot |
| --no-pager | Display output directly |

### Inspect Login History

```bash
last -a | head -15
```

| Component | Meaning |
| --- | --- |
| last | Display recorded login and reboot history |
| -a | Display remote host information in the final column |
| head -15 | Display the first 15 lines |

### Example Authentication Event

```text
Accepted password for labadmin from 192.168.64.1
port 49155 ssh2
```

### Event Interpretation

| Component | Meaning |
| --- | --- |
| Accepted password | Successful password authentication |
| labadmin | Authenticated user |
| 192.168.64.1 | Client source address |
| 49155 | Client source port |
| ssh2 | SSH protocol version |

Two successful authentication events were identified
in the reviewed SSH service log excerpt.

Log review was limited to the collected records.

Classification: Inspection.

---

## 16. Time Synchronization

```bash
timedatectl status
```

| Field | Observed Result |
| --- | --- |
| Time Zone | Etc/UTC |
| System Clock Synchronized | Yes |
| NTP Service | Active |
| RTC in Local Time | No |

Accurate system time supports:

- Authentication event correlation
- Incident investigation
- Security monitoring
- Digital forensics
- Multi-system log analysis

Classification: Inspection.

---

## 17. System Lifecycle Management

### Reboot Ubuntu

```bash
sudo reboot
```

Restarts the guest operating system.

### Shut Down Ubuntu

```bash
sudo shutdown -h now
```

Gracefully powers off the guest operating system
under the deployed Ubuntu configuration.

Classification: Lifecycle.

These commands interrupt active SSH sessions.

Always confirm that the current execution environment
is the intended Ubuntu server.

---

## 18. Backup Integrity Verification

Execution environment: macOS Terminal.

The virtual machine must be powered off and UTM
closed before comparing the baseline packages.

### Define Package Locations

```bash
SOURCE_VM="$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/LAB-UBUNTU-01.utm"

BACKUP_VM="$HOME/Cybersecurity-Lab/Backups/LAB-UBUNTU-01-BASELINE-2026-12-12.utm"
```

The source path reflects the observed UTM installation.

Confirm actual paths before running the comparison
on another system.

### Compare Package Contents

```bash
diff -qr "$SOURCE_VM" "$BACKUP_VM"
echo "Verification exit code: $?"
```

| Component | Meaning |
| --- | --- |
| diff | Compare files and directories |
| -q | Report whether differences exist |
| -r | Compare directories recursively |
| $SOURCE_VM | Original package location |
| $BACKUP_VM | Backup package location |
| $? | Previous command's exit status |

### Observed Result

```text
Verification exit code: 0
```

No differences were detected in the compared
directory entries and file contents.

Classification: Inspection.

### Verification Limitations

A successful content comparison does not prove:

- Successful restoration
- Virtual machine bootability
- Complete metadata equivalence
- Protection against physical storage failure

Independent restoration testing remains planned.

---

## 19. Shell Fundamentals

### Shell Operators and Syntax

| Syntax | Purpose |
| --- | --- |
| `$HOME` | Home directory environment variable |
| `~` | Home directory expansion |
| `$?` | Previous command exit status |
| `*` | Filename wildcard |
| `"` | Group arguments while allowing variable expansion |
| `'` | Preserve literal text |
| Backslash | Escape a character or continue a command |
| Pipe | Transfer command output to another command |
| `&&` | Execute the next shell command only after success |

Inside awk, the same AND operator combines logical
conditions within an expression.

### Common Exit Codes

| Code | Meaning |
| --- | --- |
| 0 | Successful execution |
| 1 | Command-specific failure or result |
| 2 | Command-specific error |
| 126 | Command found but could not be executed |
| 127 | Command not found |
| 130 | Common result of interruption with Ctrl+C |

Exit code interpretation depends on the program.

For diff:

- 0: No differences detected.
- 1: Differences detected.
- Greater than 1: An error occurred.

### Observed Shell Error

Entering a virtual machine package path without
an associated command caused an execution error.

```text
zsh: permission denied
```

Exit code:

```text
126
```

The error did not establish that the backup
was damaged.

The correct comparison command subsequently
completed with exit code zero.

---

## 20. Administrative Quick Reference

| Task | Command |
| --- | --- |
| Identify user | `whoami` |
| Identify host | `hostname` |
| Identify OS | `cat /etc/os-release` |
| Inspect memory | `free -h` |
| Inspect CPU availability | `nproc` |
| Inspect storage devices | `lsblk` |
| Inspect filesystem capacity | `df -h` |
| Inspect network interfaces | `ip -br addr` |
| Inspect routing | `ip route` |
| Inspect DNS | `resolvectl status` |
| Inspect listening ports | `sudo ss -tulnp` |
| Inspect active connections | `sudo ss -tnp state established` |
| Inspect firewall | `sudo ufw status verbose` |
| Inspect nftables | `sudo nft list ruleset` |
| Inspect AppArmor | `sudo aa-status` |
| Inspect user privileges | `id` |
| Inspect sudo group | `getent group sudo` |
| Inspect SSH configuration | `sudo sshd -T` |
| Inspect SSH logs | `sudo journalctl -u ssh.service -n 50` |
| Inspect login history | `last -a` |
| Inspect failed services | `systemctl --failed` |
| Inspect system time | `timedatectl status` |
| Refresh package metadata | `sudo apt update` |
| List available upgrades | `apt list --upgradable` |
| Simulate package upgrades | `sudo apt upgrade --simulate` |
| Install package upgrades | `sudo apt upgrade` |
| Inspect package integrity | `sudo dpkg --audit` |
| Check dependencies | `sudo apt-get check` |
| Reboot guest | `sudo reboot` |
| Shut down guest | `sudo shutdown -h now` |

---

## 21. Operational Security Standards

- Confirm the execution environment.
- Understand commands before executing them.
- Use elevated privileges only when required.
- Inspect configuration before changing it.
- Simulate maintenance changes when practical.
- Preserve recovery options before major changes.
- Verify results following maintenance.
- Investigate warnings and errors.
- Use only authorized systems.
- Sanitize logs before publication.
- Never publish passwords or private keys.
- Distinguish observations from assumptions.

## 22. Future Command Reference Expansion

Additional commands will be introduced and practiced
during subsequent laboratory projects.

Planned topics include:

- Filesystem navigation
- File permissions and ownership
- User and group administration
- Process management
- Bash scripting
- Regular expressions
- SSH key management
- Firewall configuration
- Packet capture
- Network discovery
- Log processing
- Python automation
- PowerShell administration
- SIEM investigations
- Digital forensics

These topics represent planned skill development,
not completed competencies.

## Related Documentation

- [LAB-001 Technical Report](./README.md)
- [Laboratory Architecture](./architecture.md)
- [Implementation Log](./implementation-log.md)
- [Home Lab Overview](../README.md)
- [Independent Project Roadmap](../../01-learning-roadmap/project-roadmap.md)

## References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/)
- [OpenSSH Manual](https://man.openbsd.org/ssh)
- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/)
- [UTM Documentation](https://docs.getutm.app/)

---

Author: hethics

Document version: 1.0

Last updated: December 13, 2026
