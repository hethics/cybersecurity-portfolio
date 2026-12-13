
# LAB-001: Virtual Cybersecurity Lab Deployment

## Project Information

| Field | Details |
| --- | --- |
| Project ID | LAB-001 |
| Category | IT Infrastructure and Defensive Security |
| Difficulty | Beginner |
| Status | Technical Implementation Complete |
| Implementation Date | December 12, 2026 |
| Environment | Independent Cybersecurity Home Lab |
| Deployment Platform | Apple Silicon / ARM64 |
| Project Type | Independent Hands-On Technical Project |
| Validation Status | Passed with Documented Security Findings |

## Executive Summary

Designed, deployed and validated an independent virtual
laboratory to support practical cybersecurity training,
Linux administration, network analysis, security
operations and future infrastructure engineering projects.

The implementation included ARM64 virtualization,
cryptographic installation media verification, Ubuntu
Server deployment, logical volume management, virtual
networking, SSH remote administration, package management,
security configuration assessment and recovery planning.

The project concluded with a powered-off baseline
snapshot and a separate local virtual machine backup.
A recursive file comparison detected no differences
between the original VM package and the backup.

An initial security assessment identified eleven
configuration and maintenance findings for documentation,
investigation or future remediation.

## Objective

Deploy a controlled virtual environment suitable for:

- Linux system administration
- Network configuration and analysis
- Cybersecurity training
- Identity and access management
- Defensive security operations
- System monitoring and log analysis
- Infrastructure engineering
- Future SIEM deployment
- Authorized security testing
- Backup and recovery exercises

The environment will serve as the foundation for
subsequent independent cybersecurity laboratory projects.

## Project Scope

### Included

- Host hardware assessment
- Virtualization platform deployment
- Installation media integrity verification
- Ubuntu Server installation
- Virtual resource allocation
- Storage and filesystem assessment
- Virtual network configuration
- SSH remote administration
- Package update management
- Initial security baseline assessment
- Recovery snapshot creation
- Local backup creation and comparison
- Technical documentation

### Outside the Current Scope

- Full Linux server hardening
- SSH public key authentication deployment
- Production firewall configuration
- Penetration testing
- Vulnerability scanning
- Windows endpoint deployment
- SIEM implementation
- External backup deployment
- Full disaster recovery testing

These activities are reserved for subsequent projects.

## Skills Demonstrated

### Infrastructure and Virtualization

- Apple Silicon virtualization
- ARM64 architecture
- UTM and QEMU
- Virtual CPU allocation
- Virtual memory allocation
- Virtual disk provisioning
- Virtual machine lifecycle management

### Linux Administration

- Ubuntu Server installation
- Bash command-line operations
- Linux user and group management assessment
- Administrative privilege verification
- Logical Volume Management (LVM)
- Filesystem inspection
- systemd service inspection
- APT package management

### Networking

- IPv4 and IPv6 addressing
- DHCP
- DNS resolution
- Network Address Translation (NAT)
- TCP and UDP sockets
- Listening port analysis
- Established connection analysis
- SSH remote administration

### Cybersecurity

- SHA-256 integrity verification
- SSH host identity verification
- ED25519 host keys
- Firewall configuration assessment
- AppArmor assessment
- Identity and access management
- Authentication log analysis
- Security event correlation
- Network exposure assessment
- Security findings documentation

### Recovery and Resilience

- Controlled shutdown and reboot
- Virtual machine snapshots
- Local virtual machine backups
- Recursive content comparison
- Command exit code interpretation
- Recovery planning

---

## 1. Host Hardware Assessment

| Component | Specification |
| --- | --- |
| Host Computer | MacBook Pro 13-inch, 2022 |
| Processor | Apple M2 |
| CPU Architecture | ARM64 |
| CPU Cores | 8 |
| Unified Memory | 8 GB |
| Operating System | macOS Tahoe 26.5.1 |
| Startup Disk | Macintosh HD |
| Initial Available Storage | 124.13 GB reported |
| Virtualization Platform | UTM |
| Virtualization Backend | QEMU 10.0 ARM |
| Hardware Virtualization | Enabled |

### Hardware Assessment Results

The Apple M2 processor supports hardware-assisted
virtualization of compatible ARM64 guest operating systems.

The host's 8 GB unified memory is suitable for an initial
lightweight Ubuntu Server virtual machine.

Running multiple virtual machines concurrently,
particularly Windows endpoints and resource-intensive
security monitoring platforms, will require additional
resource planning.

### Deployment Constraints

- Limited host memory
- Shared physical storage capacity
- ARM64 software compatibility requirements
- Potential resource constraints during SIEM deployment

Future virtual machines will be introduced incrementally.

---

## 2. Laboratory Workspace

A dedicated local workspace was established to organize
installation media, project documentation, screenshots
and recovery files.

```text
Cybersecurity-Lab/
├── ISOs/
├── VMs/
├── Projects/
├── Screenshots/
├── Notes/
└── Backups/
```

Workspace creation command:

```bash
mkdir -p ~/Cybersecurity-Lab/{ISOs,VMs,Projects,Screenshots,Notes,Backups}
```

The workspace separates laboratory resources from
general-purpose host files.

The active virtual machine package resides in UTM's
application storage. The recovery copy is maintained
in the dedicated Backups directory.

---

## 3. Installation Media Integrity Verification

Ubuntu Server ARM64 installation media was obtained
from the official Ubuntu distribution infrastructure.

| Field | Details |
| --- | --- |
| Distribution | Ubuntu Server |
| Release | 24.04.5 LTS |
| Architecture | ARM64 |
| Installation Image | ubuntu-24.04.5-live-server-arm64.iso |
| Verification Algorithm | SHA-256 |
| Verification Result | Passed |

The downloaded ISO was compared against the published
Ubuntu SHA-256 checksum.

### Verification Commands

```bash
shasum -a 256 ubuntu-24.04.5-live-server-arm64.iso
```

The official checksum manifest was retrieved and used
to validate the downloaded image.

```bash
grep 'ubuntu-24.04.5-live-server-arm64.iso' SHA256SUMS \
    | shasum -a 256 -c -
```

### Result

```text
ubuntu-24.04.5-live-server-arm64.iso: OK
```

The calculated SHA-256 checksum matched the published
checksum.

The checksum manifest's digital signature was not
independently validated during this exercise.

### Security Significance

Cryptographic hashes can detect unexpected changes
to installation media.

A matching checksum provides evidence of data integrity
relative to the reference checksum. Authenticating
the checksum source provides an additional layer of
supply-chain security.

---

## 4. Virtual Machine Configuration

### LAB-UBUNTU-01

| Component | Configuration |
| --- | --- |
| Virtual Machine Name | LAB-UBUNTU-01 |
| Hostname | lab-ubuntu-01 |
| Guest Operating System | Ubuntu Server 24.04.5 LTS |
| Distribution Codename | Noble Numbat |
| Architecture | ARM64 / aarch64 |
| Kernel | 6.8.0-155-generic |
| Virtualization Engine | QEMU 10.0 ARM |
| Hardware Virtualization | Enabled |
| Virtual CPUs | 2 |
| Allocated Memory | 2048 MiB |
| Virtual Disk | 30 GiB |
| Storage Management | LVM |
| Network Mode | Shared Network |
| Network Adapter | VirtIO |
| Remote Administration | OpenSSH |
| SSH Port | TCP 22 |
| Shared Directory | Disabled |
| System Time Zone | UTC |

### Resource Allocation Rationale

Two virtual CPUs and 2 GiB of memory were allocated
to maintain a lightweight server environment without
placing unnecessary resource pressure on the host.

The 30 GiB virtual disk provides sufficient capacity
for initial Linux administration exercises.

Resource requirements will be reassessed before
deploying additional services.

---

## 5. Laboratory Architecture

```mermaid
flowchart TD
    A[MacBook Pro M2 Host]
    A --> B[UTM / QEMU ARM64]
    A --> T[macOS Terminal]

    B --> C[Shared Virtual Network]
    C --> D[LAB-UBUNTU-01]

    T -->|SSH - TCP 22| D

    D --> E[Ubuntu Server 24.04 LTS]
    E --> F[LVM Storage]
    E --> G[AppArmor]
    E --> H[System and Authentication Logs]
    E --> I[APT Package Management]
    E --> J[UFW and nftables]

    D --> K[Baseline Disk Snapshot]
    D -.-> L[Separate Local VM Backup]
```

The current environment consists of one Ubuntu Server
virtual machine running on an Apple Silicon host.

Remote administration is performed using SSH from
the native macOS Terminal.

The host and virtual machine communicate through
UTM's shared virtual network.

UFW and nftables were inspected during the initial
assessment. Host firewall enforcement was not enabled
at the conclusion of this project.

---

## 6. Operating System Deployment

Ubuntu Server was installed using the standard
ARM64 server installer.

### Installation Configuration

| Setting | Selection |
| --- | --- |
| Installation Type | Ubuntu Server |
| Keyboard | US English |
| Network Configuration | DHCP |
| Proxy | Not configured |
| Storage | Guided LVM |
| Disk Encryption | Not enabled |
| Administrative Account | labadmin |
| Hostname | lab-ubuntu-01 |
| OpenSSH Server | Installed |
| Additional Server Snaps | None selected |
| Ubuntu Pro | Not activated |

Disk encryption was not enabled for this initial
training environment.

The virtual machine is intended for controlled laboratory
exercises and must not be used to store sensitive data
without appropriate additional safeguards.

### Installation Result

Ubuntu Server installed successfully, rebooted into
the installed operating system and accepted local
user authentication.

---

## 7. System Resource Validation

The deployed system was inspected using native
Linux command-line tools.

### Commands

```bash
whoami
hostname
pwd
cat /etc/os-release
uname -a
nproc
free -h
sudo whoami
```

### Validation Results

| Test | Actual Result |
| --- | --- |
| Operating System | Ubuntu 24.04.5 LTS |
| Architecture | aarch64 |
| CPU Allocation | 2 |
| Usable Memory | Approximately 1.9 GiB |
| Swap | 2 GiB |
| Local Authentication | Successful |
| Administrative Privileges | Verified |
| Kernel | 6.8.0-155-generic |

The system successfully recognized its allocated
virtual hardware and administrative account.

---

## 8. Storage and LVM Assessment

The virtual disk and logical volume configuration
were inspected following installation.

### Commands

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

### Storage Configuration

| Component | Approximate Capacity |
| --- | --- |
| Virtual Disk | 30 GiB |
| EFI Partition | 1 GiB |
| Boot Partition | 2 GiB |
| LVM Physical Volume | 26.9 GiB |
| Root Logical Volume | 13.47 GiB |
| Unallocated Volume Group Capacity | 13.47 GiB |
| Swap | 2 GiB |

### Logical Storage Architecture

```mermaid
flowchart TD
    A[Virtual Disk - 30 GiB]
    A --> B[EFI Partition]
    A --> C[Boot Partition]
    A --> D[LVM Physical Volume]

    D --> E[ubuntu-vg Volume Group]
    E --> F[ubuntu-lv Root Logical Volume]
    E --> G[Unallocated Volume Group Capacity]
```

The unused volume group capacity was intentionally
preserved for future logical volume expansion exercises.

### Lessons

A virtual disk's total capacity does not necessarily
equal the size of its mounted root filesystem.

LVM provides flexibility through the abstraction
of physical volumes, volume groups and logical volumes.

---

## 9. Network Configuration and Validation

### Observed Network Configuration

The following addresses were observed during deployment
and may change through DHCP.

| Component | Configuration |
| --- | --- |
| Network Mode | UTM Shared Network |
| Guest Network Interface | enp0s1 |
| Guest IPv4 Address | 192.168.64.2 |
| Subnet | 192.168.64.0/24 |
| Default Gateway | 192.168.64.1 |
| Primary Observed DNS Server | 192.168.64.1 |
| SSH Client Address | 192.168.64.1 |
| Address Assignment | DHCP |
| IPv6 | Configured |

### Network Validation Commands

```bash
ip -br addr
ip route
resolvectl status
ping -c 4 192.168.64.1
ping -c 4 1.1.1.1
getent hosts ubuntu.com
curl -I https://ubuntu.com
```

### Network Test Results

| Test | Result |
| --- | --- |
| Network Interface | Operational |
| IPv4 Configuration | Verified |
| Default Route | Verified |
| Gateway Connectivity | Passed |
| External IP Connectivity | Passed |
| DNS Resolution | Passed |
| HTTPS Connectivity | Passed |
| Packet Loss During Ping Tests | 0% |

Testing confirmed functional network connectivity
from the guest operating system.

Public internet exposure and accessibility from
external networks were not independently tested.

---

## 10. SSH Remote Administration

OpenSSH Server was installed during Ubuntu deployment.

### Service Validation

```bash
systemctl status ssh.service --no-pager
systemctl status ssh.socket --no-pager
sudo ss -tlnp
```

The system used systemd socket activation for SSH.

The SSH socket was active and listening on TCP port 22.

### Host Identity Verification

The server's ED25519 public host key fingerprint
was retrieved directly from the Ubuntu console.

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The server fingerprint was compared with the fingerprint
presented during the macOS SSH connection.

The fingerprints matched.

### Remote Connection

From the macOS host:

```bash
ssh labadmin@192.168.64.2
```

### Session Validation

```bash
whoami
hostname
uname -s
echo "$SSH_CONNECTION"
```

### Result

```text
labadmin
lab-ubuntu-01
Linux
192.168.64.1 49154 192.168.64.2 22
```

The results confirmed an established remote session
between the macOS host and Ubuntu guest.

### Observed SSH Cryptography

| Component | Observed Technology |
| --- | --- |
| Protocol | SSH 2.0 |
| Host Key Algorithm | ED25519 |
| Key Exchange | SNTRUP761-X25519-SHA512 |
| Encryption | ChaCha20-Poly1305 |

These algorithms were observed during SSH diagnostic
testing inside the Ubuntu environment.

### Authentication Method

Password-based authentication was successfully tested.

Public key authentication was enabled in the SSH
configuration but was not independently tested.

Future hardening will introduce SSH key-based user
authentication before disabling password-based access.

---

## 11. Patch Management

A controlled package management workflow was performed.

### Patch Assessment

```bash
sudo apt update
apt list --upgradable
```

The initial assessment identified 45 available
package upgrades.

### Pre-Deployment Simulation

```bash
sudo apt upgrade --simulate
```

Simulation results:

```text
45 upgraded, 0 newly installed,
0 to remove and 0 not upgraded.
```

The simulation identified no proposed package removals.

### Patch Deployment

```bash
sudo apt upgrade
```

### Patch Validation

```bash
sudo apt update
apt list --upgradable
sudo dpkg --audit
sudo apt-get check
```

### Results

| Metric | Result |
| --- | --- |
| Packages Upgraded | 45 |
| New Packages | 0 |
| Removed Packages | 0 |
| Downloaded Package Data | 36.6 MB |
| Estimated Disk Space Recovered | 49.8 MB |
| Remaining APT Updates | 0 |
| Package Database Errors | None Reported |
| Broken Dependencies | None Reported |

The upgrade included packages associated with
AppArmor, systemd, GnuPG, nftables, Netplan
and other system components.

### Controlled Reboot

Although the operating system did not flag a
mandatory reboot, several service restarts were
deferred and existing sessions were using outdated
binaries.

A controlled reboot was performed:

```bash
sudo reboot
```

### Post-Reboot Validation

```bash
uptime
uname -r
systemctl --failed --no-pager
sudo aa-status
```

SSH reconnection succeeded.

No failed system units were reported.

The running kernel remained:

```text
6.8.0-155-generic
```

---

## 12. Initial Security Baseline

A read-only security configuration assessment was
performed before implementing hardening changes.

### 12.1 Firewall Assessment

Commands:

```bash
sudo ufw status verbose
sudo nft list ruleset
```

Results:

- UFW was inactive.
- No nftables rules were returned.

This finding was recorded for future remediation.

### 12.2 Network Exposure

Commands:

```bash
sudo ss -tulnp
sudo ss -tnp state established
```

Observed network sockets:

| Port | Protocol | Service | Binding |
| --- | --- | --- | --- |
| 22 | TCP | SSH | All IPv4 interfaces |
| 22 | TCP/IPv6 | SSH | All IPv6 interfaces |
| 53 | TCP/UDP | Local DNS Resolver | Loopback |
| 68 | UDP | DHCPv4 Client | Virtual Interface |
| 546 | UDP | DHCPv6 Client | IPv6 Link-Local |

Eight listening or bound socket entries were observed.

One established TCP connection was identified,
corresponding to the active SSH administration session.

No unexpected application listeners were apparent
in the supplied output.

### 12.3 System Service Inventory

```bash
systemctl list-units \
    --type=service \
    --state=running \
    --no-pager
```

Eighteen running system services were identified.

Security-relevant services included:

| Service | Purpose |
| --- | --- |
| ssh | Remote Administration |
| rsyslog | System Logging |
| systemd-journald | Journal Logging |
| systemd-logind | Session Management |
| systemd-networkd | Network Configuration |
| systemd-resolved | DNS Resolution |
| systemd-timesyncd | Time Synchronization |
| polkit | Authorization |
| unattended-upgrades | Automatic Update Infrastructure |

ModemManager, multipathd and udisks2 were identified
for future necessity and dependency assessment.

No services were disabled during this project.

### 12.4 AppArmor Assessment

```bash
sudo aa-status
```

| Metric | Result |
| --- | --- |
| AppArmor Module | Loaded |
| Total Loaded Profiles | 117 |
| Enforce Mode | 23 |
| Complain Mode | 4 |
| Unconfined Mode | 90 |
| Prompt Mode | 0 |
| Kill Mode | 0 |
| Running Processes with Enforced Profiles | 1 |

The rsyslog process was observed operating under
an enforced AppArmor profile.

Loaded profiles do not necessarily represent
installed or running applications.

The assessment confirmed that AppArmor was operational,
but did not constitute a comprehensive confinement
or policy effectiveness test.

### 12.5 Identity and Access Management

Commands:

```bash
id
getent group sudo
awk -F: '$3 >= 1000 && $3 < 60000 {
    print $1, $3, $6, $7
}' /etc/passwd
```

Results:

| Field | Value |
| --- | --- |
| Regular Local Account Identified | labadmin |
| UID | 1000 |
| Primary GID | 1000 |
| Administrative Group | sudo |
| Home Directory | /home/labadmin |
| Default Shell | /bin/bash |

Observed group memberships:

- labadmin
- adm
- cdrom
- sudo
- dip
- plugdev
- lxd

LXD group membership was recorded for future
privilege assessment. Its practical security
impact was not independently established.

### 12.6 SSH Configuration Assessment

The effective SSH configuration was inspected.

```bash
sudo sshd -T
```

| Setting | Observed Value |
| --- | --- |
| Port | 22 |
| PermitRootLogin | without-password |
| PasswordAuthentication | yes |
| PubkeyAuthentication | yes |
| PermitEmptyPasswords | no |
| KbdInteractiveAuthentication | no |
| MaxAuthTries | 6 |
| MaxSessions | 10 |
| X11Forwarding | yes |
| AllowTcpForwarding | yes |
| UsePAM | yes |
| LogLevel | INFO |

The root login setting prohibits password-based
root authentication but permits supported
non-password authentication methods.

Several settings were identified for future
hardening and least-privilege assessment.

### 12.7 Authentication Log Analysis

Commands:

```bash
sudo journalctl -u ssh.service -n 50 --no-pager
last -a | head -15
```

The SSH service logs and login history were
correlated to identify authentication events,
service restarts and system reboots.

### Observed Event Timeline

All timestamps are in UTC on December 12, 2026.

| Time | Event |
| --- | --- |
| 23:04:22 | SSH service started |
| 23:04:33 | Successful SSH password authentication |
| 23:11:45 | SSH service restarted during maintenance |
| 23:17:31 | Controlled reboot initiated |
| 23:17:59 | SSH service restarted |
| 23:18:08 | Successful post-reboot SSH authentication |
| 23:35:48 | Controlled shutdown for recovery baseline |

The reviewed SSH log excerpt contained two
successful password-based authentication events
from the expected host-side virtual network address.

No unexpected successful logins or failed
authentication attempts appeared in the
reviewed SSH service log excerpt.

The assessment was limited to the collected logs.

### 12.8 Time Synchronization

```bash
timedatectl status
```

| Setting | Result |
| --- | --- |
| Time Zone | Etc/UTC |
| System Clock Synchronized | Yes |
| NTP Service | Active |
| RTC in Local Time | No |

UTC was retained to support consistent event
correlation across future laboratory systems.

### 12.9 Automatic Updates

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Observed configuration:

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

Automatic package-list refreshes and unattended
upgrades were configured for daily operation.

Scheduled unattended upgrade execution was
not independently tested.

---

## 13. Security Findings Register

| ID | Finding | Priority | Status |
| --- | --- | --- | --- |
| F-001 | Host firewall inactive | Medium | Open |
| F-002 | SSH listening on all IPv4 and IPv6 interfaces | Medium | Open |
| F-003 | SSH password authentication enabled | Medium | Open |
| F-004 | Potentially unnecessary running services | Low | Investigate |
| F-005 | AppArmor package installation warning | Informational | Operational Status Verified |
| F-006 | 45 outstanding package updates | Maintenance | Resolved |
| F-007 | Root SSH non-password authentication permitted | Medium | Open |
| F-008 | SSH X11 forwarding enabled | Low | Open |
| F-009 | SSH TCP forwarding enabled | Low | Open |
| F-010 | Potential elevated privileges through LXD group | Review | Investigate |
| F-011 | Maximum SSH authentication attempts set to six | Low | Review |

### Assessment Classification

These findings represent preliminary configuration
observations within a controlled training environment.

They are not confirmed exploitable vulnerabilities,
formal CVSS severity ratings or evidence of compromise.

### Proposed Remediation

Future LAB-005 activities will include:

- Configure an appropriate default-deny inbound firewall.
- Restrict authorized SSH network access.
- Deploy SSH key-based user authentication.
- Verify key-based access before disabling passwords.
- Prohibit direct root SSH authentication.
- Review unnecessary forwarding capabilities.
- Investigate unnecessary running services.
- Review administrative group memberships.
- Evaluate SSH authentication restrictions.
- Validate AppArmor enforcement.
- Compare pre-hardening and post-hardening configurations.

---

## 14. Recovery Baseline and Backup

### 14.1 Controlled Shutdown

The server was gracefully powered off before
creating its recovery baseline.

```bash
sudo shutdown -h now
```

The SSH session disconnected as expected.

UTM confirmed that the virtual machine was not running.

### 14.2 Virtual Machine Snapshot

| Component | Details |
| --- | --- |
| Virtual Machine | LAB-UBUNTU-01 |
| Snapshot Type | Disks Only |
| Snapshot Date | December 12, 2026 |
| VM Power State | Powered Off |
| Snapshot Creation | Successful |
| Restore Option | Available |
| Restoration Test | Not Performed |

The snapshot preserves the initial post-installation,
post-update disk state before server hardening.

### 14.3 Separate Local Backup

The complete powered-off UTM virtual machine package
was copied into the dedicated laboratory backup directory.

| Component | Result |
| --- | --- |
| Original VM Package Size | 5.62 GB |
| Backup Package Size | 5.62 GB |
| Backup Directory | Cybersecurity-Lab/Backups |
| Backup Filename | LAB-UBUNTU-01-BASELINE-2026-12-12.utm |
| Original VM Preserved | Yes |
| Local Backup Creation | Successful |

### 14.4 Backup Content Verification

The original and backup VM packages were compared
recursively from the macOS Terminal.

```bash
diff -qr "$SOURCE_VM" "$BACKUP_VM"
echo $?
```

The variables above represent the actual source and
destination package paths used during validation.

Observed result:

```text
Verification exit code: 0
```

No content differences were detected.

### Verification Limitations

Recursive file comparison verifies the compared
directory entries and file contents.

It does not independently establish bootability,
complete metadata preservation or successful recovery.

Full backup restoration and snapshot restoration
testing remain future exercises.

Both recovery copies currently reside on the same
physical host and do not protect against complete
host storage failure or device loss.

An independent external backup is planned.

---

## 15. Problems and Solutions

### Issue 1: Initial SSH Connection Closure

**Observation**

An initial SSH connection closed before the user
authentication process was completed.

**Investigation**

- Verified the virtual network configuration.
- Inspected the SSH listening socket.
- Confirmed TCP port 22 availability.
- Compared ED25519 host fingerprints.
- Reviewed SSH service logs.
- Used verbose SSH diagnostics.

```bash
ssh -v labadmin@192.168.64.2
```

**Outcome**

Remote SSH access was subsequently established
and successfully validated after a controlled reboot.

The exact cause of the initial connection closure
was not conclusively established.

No unnecessary SSH reinstallation or configuration
changes were performed.

### Issue 2: Terminal Environment Identification

**Observation**

An SSH diagnostic command was executed from an
existing remote Ubuntu session rather than directly
from the macOS host.

This initiated an unnecessary nested SSH connection
back into the same Ubuntu server.

**Investigation**

The diagnostic output revealed an Ubuntu SSH
client and Linux home directory paths.

The active environment was identified using:

```bash
whoami
hostname
uname -s
echo "$SSH_CONNECTION"
```

**Resolution**

The nested connection was canceled.

The existing SSH session was verified and
remote administration continued normally.

**Lesson**

Identify the current execution environment before
running administrative or diagnostic commands.

### Issue 3: AppArmor Package Installation Warning

**Observation**

The package upgrade produced the following warning:

```text
/var/lib/dpkg/info/apparmor.postinst: 148:
[: Illegal number: yes
```

**Investigation**

- Reviewed package installation output.
- Confirmed package database consistency.
- Checked package dependencies.
- Performed a controlled reboot.
- Inspected failed system units.
- Verified AppArmor module and profile status.

**Outcome**

AppArmor was loaded and operational after reboot.

No failed system units or package dependency
problems were reported.

The precise cause of the installation script
warning remains unverified.

### Issue 4: Duplicate Backup Filename Extension

**Observation**

The backup package initially received a duplicate
file extension:

```text
LAB-UBUNTU-01-BASELINE-2026-12-12.utm.utm
```

**Resolution**

The backup was renamed to use a single `.utm`
extension without modifying the original VM.

The `mv -n` command was used to prevent accidental
overwriting of an existing destination.

### Issue 5: Shell Execution Error

**Observation**

The backup package path was entered into the
shell without an associated command.

The shell attempted to execute the package and
returned a permission error.

```text
zsh: permission denied
```

Exit code:

```text
126
```

**Resolution**

The correct recursive comparison command was
executed with both source and destination paths.

The final comparison returned exit code `0`.

**Lesson**

Interpret shell exit codes in the context of
the command that generated them.

An execution permission error does not necessarily
indicate corrupted file contents.

### Issue 6: macOS Application Data Access Control

**Observation**

macOS prompted for permission when Terminal
attempted to access UTM's protected application data.

**Resolution**

The requested access was approved for the
authorized local backup comparison.

The comparison subsequently completed successfully.

**Lesson**

Host operating systems enforce privacy boundaries
around application data.

Administrative tools may require explicit
authorization to access protected resources.

Such permissions should be reviewed and granted
only when necessary.

---

## 16. Testing and Validation

| Test | Expected Result | Actual Result | Status |
| --- | --- | --- | --- |
| Host Hardware Assessment | Compatible | ARM64 Host Assessed | Pass |
| Installation Media Integrity | Matching SHA-256 | Match | Pass |
| VM Startup | Successful Boot | Successful | Pass |
| Ubuntu Installation | Operational OS | Installed | Pass |
| CPU Allocation | 2 vCPU | 2 | Pass |
| Memory Allocation | Approximately 2 GiB | 1.9 GiB Usable | Pass |
| Virtual Storage | 30 GiB | 30 GiB | Pass |
| LVM Configuration | Operational | Verified | Pass |
| Local Authentication | Successful | Successful | Pass |
| Administrative Privileges | Authorized sudo | Verified | Pass |
| IPv4 Configuration | Operational | Verified | Pass |
| Gateway Connectivity | Reachable | Reachable | Pass |
| Internet Connectivity | Functional | Verified | Pass |
| DNS Resolution | Functional | Verified | Pass |
| HTTPS Connectivity | Functional | Verified | Pass |
| SSH Socket | Listening | Active | Pass |
| SSH Host Identity | Matching Fingerprint | Match | Pass |
| Remote Authentication | Successful | Successful | Pass |
| Package Upgrade Simulation | No Unexpected Removals | None | Pass |
| Package Deployment | Successful | 45 Upgraded | Pass |
| Remaining Package Updates | None | None | Pass |
| Package Database | Consistent | No Issues Reported | Pass |
| Package Dependencies | Functional | No Issues Reported | Pass |
| Controlled Reboot | Successful | Successful | Pass |
| Post-Reboot SSH | Successful | Successful | Pass |
| Failed System Units | None | None | Pass |
| AppArmor | Loaded | Operational | Pass |
| Firewall Assessment | Document Current State | Inactive | Assessed |
| Network Exposure | Identify Listeners | Completed | Pass |
| Authentication Log Review | Identify Relevant Events | Completed | Pass |
| Time Synchronization | Synchronized | Synchronized | Pass |
| Automatic Updates | Configuration Verified | Configured | Pass |
| Security Findings | Document Observations | 11 Findings | Pass |
| Recovery Snapshot | Created | Created | Pass |
| Local VM Backup | Created | Created | Pass |
| Backup Content Comparison | Exit Code 0 | Exit Code 0 | Pass |
| Full Recovery Testing | Successful Restore | Not Tested | Future |

---

## 17. Implementation Checklist

- [x] Assess host hardware specifications.
- [x] Verify guest architecture compatibility.
- [x] Install a compatible virtualization platform.
- [x] Establish a dedicated laboratory workspace.
- [x] Download Ubuntu Server.
- [x] Verify installation media integrity.
- [x] Create the virtual machine.
- [x] Configure CPU, memory and storage.
- [x] Configure virtual networking.
- [x] Install Ubuntu Server.
- [x] Create an administrative account.
- [x] Validate administrative privileges.
- [x] Inspect storage and LVM.
- [x] Verify authorized network connectivity.
- [x] Establish SSH remote administration.
- [x] Verify SSH host identity.
- [x] Assess available package updates.
- [x] Simulate package upgrades.
- [x] Install package updates.
- [x] Validate package database and dependencies.
- [x] Perform a controlled reboot.
- [x] Verify post-reboot system operation.
- [x] Inspect the initial firewall configuration.
- [x] Assess listening ports and connections.
- [x] Inspect running services.
- [x] Assess AppArmor.
- [x] Inspect identity and access configuration.
- [x] Review authentication logs.
- [x] Verify time synchronization.
- [x] Inspect automatic update configuration.
- [x] Document initial security findings.
- [x] Create a powered-off recovery snapshot.
- [x] Create a separate local VM backup.
- [x] Compare original and backup contents.
- [ ] Publish supporting evidence and documentation.

### Future Recovery and Governance Tasks

- [ ] Confirm formal clearance of host hardware for lab use.
- [ ] Maintain an independent external backup.
- [ ] Perform snapshot restoration testing.
- [ ] Perform full backup recovery testing.
- [ ] Establish stronger SSH user authentication.
- [ ] Implement and validate security hardening.

---

## 18. Lessons Learned

### Virtualization and Resource Planning

- Virtual machines must be allocated resources
  according to host capacity and workload needs.
- ARM64 compatibility influences guest operating
  system and security tool selection.
- Lightweight server installations are appropriate
  for resource-constrained laboratory environments.

### Linux Administration

- System status should be independently validated
  following installation and maintenance.
- LVM provides flexible storage allocation.
- systemd socket activation differs from traditional
  continuously running service behavior.
- Administrative privileges require deliberate use.

### Networking and Remote Administration

- Network connectivity does not automatically
  establish successful authentication.
- Listening sockets and established connections
  represent different network states.
- Loopback bindings differ from wildcard bindings.
- Host and guest terminal environments must be
  identified before executing commands.
- SSH host key verification establishes confidence
  in server identity.

### Cryptography and Integrity

- Cryptographic hashes support file integrity checks.
- Reference checksum authenticity matters.
- Host identity verification is distinct from user
  authentication.
- Matching file sizes do not prove identical contents.

### Defensive Security

- Security assessment should precede remediation.
- An operational system is not necessarily hardened.
- Configuration findings should be distinguished
  from confirmed vulnerabilities.
- Service inventories help evaluate attack surface.
- Authentication logs support event correlation.
- Clock synchronization is essential for reliable
  security investigations.

### Change Management

- Proposed package changes should be reviewed
  before deployment.
- Maintenance warnings should be investigated
  even when installations appear successful.
- Post-change validation is necessary.
- Troubleshooting should be evidence-driven.

### Recovery and Resilience

- Snapshots and backups serve different recovery roles.
- Backups should be independently verified.
- A verified backup copy is not equivalent to
  a successful restoration test.
- Same-device backups do not provide complete
  disaster recovery protection.

---

## 19. Security and Ethical Considerations

- Use only authorized and independently controlled systems.
- Obtain appropriate hardware clearance before lab use.
- Isolate intentionally vulnerable systems.
- Protect authentication credentials.
- Never publish private cryptographic keys.
- Apply least-privilege principles.
- Avoid unnecessary exposure of network services.
- Maintain recoverable configurations.
- Sanitize screenshots and command outputs.
- Keep sensitive virtual machine packages private.
- Distinguish verified findings from assumptions.
- Document limitations and incomplete tests.
- Do not perform unauthorized security testing.

---

## 20. Project Outcomes

LAB-001 established a functional virtual infrastructure
foundation for subsequent cybersecurity projects.

### Quantitative Results

| Metric | Result |
| --- | --- |
| Virtual Machines Deployed | 1 |
| Virtual CPUs Allocated | 2 |
| Virtual Memory Allocated | 2 GiB |
| Virtual Disk Capacity | 30 GiB |
| Packages Upgraded | 45 |
| Remaining APT Updates at Validation | 0 |
| Failed System Units at Validation | 0 |
| Running Services Inventoried | 18 |
| Network Socket Entries Identified | 8 |
| AppArmor Profiles Assessed | 117 |
| Security Findings Documented | 11 |
| Recovery Snapshots Created | 1 |
| Local VM Backups Created | 1 |
| Backup Comparison Exit Code | 0 |

### Final Assessment

The initial virtual laboratory is operational.

The Ubuntu Server installation, network connectivity,
SSH remote administration, package management and
initial security baseline were successfully validated.

A recovery snapshot and a separate local backup
were created.

Recursive backup comparison detected no differences.

The server is not yet fully hardened, and recovery
restoration testing remains outstanding.

The environment is suitable for the next stage
of independent Linux administration training.

---

## 21. Supporting Documentation and Evidence

Supporting project files and sanitized evidence
will be organized within the LAB-001 project directory.

Planned supporting documentation:

- Architecture diagrams
- Implementation log
- Linux command reference
- Security findings register
- Detailed validation report
- Recovery procedures
- Sanitized deployment screenshots

Original virtual machine packages, credentials,
private keys and sensitive raw logs will not
be published in this repository.

---

## 22. Next Project

### LAB-002: Linux System Administration

The next laboratory project will focus on:

- Linux filesystem navigation
- File and directory management
- Users and groups
- File permissions
- Ownership
- Process management
- systemd service administration
- Package management
- Bash fundamentals
- Storage management
- System logs
- Administrative troubleshooting

LAB-002 will build directly upon the Ubuntu
environment deployed during LAB-001.

---

## References

- [UTM Virtualization](https://mac.getutm.app/)
- [UTM Documentation](https://docs.getutm.app/)
- [QEMU Documentation](https://www.qemu.org/docs/master/)
- [Ubuntu Server](https://ubuntu.com/server)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Ubuntu Release Images](https://cdimage.ubuntu.com/ubuntu/releases/)
- [OpenSSH](https://www.openssh.com/)
- [AppArmor Documentation](https://apparmor.net/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)

---

Project: LAB-001

Technical Implementation Completed: December 12, 2026

Author: hethics

[Return to Home Lab](../README.md)

[Return to Main Portfolio](../../README.md)

[Independent Project Roadmap](../../01-learning-roadmap/project-roadmap.md)
