
# LAB-001: Implementation Log

## Document Information

| Field | Details |
| --- | --- |
| Project ID | LAB-001 |
| Document | Technical Implementation Log |
| Author | hethics |
| Implementation Date | December 12, 2026 |
| Documentation Date | December 13, 2026 |
| Version | 1.0 |
| Status | Technical Implementation Complete |

## 1. Purpose

This document records the chronological deployment,
configuration, validation and troubleshooting activities
performed during LAB-001.

It provides a technical record of implementation
decisions, observed results, maintenance activities
and unresolved findings.

Exact timestamps are included where supported by
recorded system logs or observed evidence.

Active implementation duration was not formally measured.

## 2. Implementation Summary

| Phase | Activity | Result |
| --- | --- | --- |
| 01 | Host hardware assessment | Completed |
| 02 | Laboratory workspace preparation | Completed |
| 03 | Virtualization platform installation | Completed |
| 04 | Installation media verification | Passed |
| 05 | Virtual machine provisioning | Completed |
| 06 | Ubuntu Server installation | Completed |
| 07 | System resource validation | Passed |
| 08 | Storage and LVM assessment | Passed |
| 09 | Network validation | Passed |
| 10 | SSH remote administration | Passed |
| 11 | Package management | Completed |
| 12 | Post-maintenance verification | Passed |
| 13 | Initial security assessment | Completed |
| 14 | Recovery snapshot | Created |
| 15 | Local VM backup | Created |
| 16 | Backup content verification | Passed |

---

## 3. Phase 01: Host Hardware Assessment

### Objective

Determine whether the available physical host can
support the proposed laboratory environment.

### Activities

- Identified processor architecture.
- Reviewed CPU capacity.
- Reviewed available memory.
- Inspected available storage.
- Identified the host operating system.
- Evaluated virtualization compatibility.

### Observed Configuration

| Component | Result |
| --- | --- |
| Host | MacBook Pro 13-inch, 2022 |
| Processor | Apple M2 |
| Architecture | ARM64 |
| CPU Cores | 8 |
| Unified Memory | 8 GB |
| Operating System | macOS Tahoe 26.5.1 |
| Initial Available Storage | 124.13 GB reported |

### Decision

Deploy a lightweight ARM64 Linux server before
introducing additional virtual machines.

### Result

The host was technically suitable for the initial
Ubuntu Server deployment.

Formal hardware clearance for laboratory use
was not independently documented.

---

## 4. Phase 02: Laboratory Workspace Preparation

### Objective

Create an organized local workspace for installation
media, documentation, screenshots and recovery files.

### Command Executed

```bash
mkdir -p ~/Cybersecurity-Lab/{ISOs,VMs,Projects,Screenshots,Notes,Backups}
```

### Directory Structure

```text
Cybersecurity-Lab/
├── ISOs/
├── VMs/
├── Projects/
├── Screenshots/
├── Notes/
└── Backups/
```

### Result

The dedicated laboratory workspace was created.

The active virtual machine remained within UTM's
application-managed storage.

---

## 5. Phase 03: Virtualization Platform Installation

### Activities

- Selected UTM as the virtualization platform.
- Installed UTM on macOS.
- Selected ARM64 virtualization.
- Configured QEMU with hardware acceleration.

### Architecture Decision

The original planning document proposed Apple's
Virtualization framework as the backend.

The actual deployment used QEMU 10.0 ARM with
hardware virtualization enabled.

### Result

The virtualization platform was successfully
installed and configured.

---

## 6. Phase 04: Installation Media Verification

### Installation Media

```text
ubuntu-24.04.5-live-server-arm64.iso
```

### Activities

- Downloaded Ubuntu Server ARM64 installation media.
- Retrieved the published Ubuntu SHA-256 checksum manifest.
- Calculated the installation image checksum.
- Compared the calculated checksum with the reference.

### Commands

Executed from the installation media directory:

```bash
shasum -a 256 ubuntu-24.04.5-live-server-arm64.iso
```

```bash
grep 'ubuntu-24.04.5-live-server-arm64.iso' SHA256SUMS \
    | shasum -a 256 -c -
```

### Observed Result

```text
ubuntu-24.04.5-live-server-arm64.iso: OK
```

### Security Assessment

The image matched the published reference checksum.

The digital signature of the checksum manifest
was not independently validated.

### Result

Integrity comparison passed.

---

## 7. Phase 05: Virtual Machine Provisioning

### Virtual Machine Configuration

| Component | Allocation |
| --- | --- |
| VM Name | LAB-UBUNTU-01 |
| Virtualization Engine | QEMU 10.0 ARM |
| Hardware Acceleration | Enabled |
| Virtual CPUs | 2 |
| Memory | 2048 MiB |
| Virtual Disk | 30 GiB |
| Guest Architecture | ARM64 |
| Network Mode | Shared Network |
| Network Adapter | VirtIO |
| Shared Directory | Disabled |

### Decision

Resource allocations were selected to maintain
a lightweight virtual machine while preserving
physical host resources.

### Result

The virtual machine was created successfully.

---

## 8. Phase 06: Ubuntu Server Installation

### Installation Decisions

| Configuration | Selection |
| --- | --- |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Installation Type | Standard Server |
| Keyboard | US English |
| Network Assignment | DHCP |
| Storage Configuration | Guided LVM |
| Disk Encryption | Not Enabled |
| Hostname | lab-ubuntu-01 |
| Administrative User | labadmin |
| OpenSSH Server | Installed |
| Ubuntu Pro | Not Activated |
| Additional Server Snaps | None Selected |

### Installation Activities

- Booted the virtual machine from the Ubuntu ISO.
- Configured language and keyboard settings.
- Verified network configuration.
- Configured guided LVM storage.
- Created the administrative account.
- Selected OpenSSH Server.
- Completed operating system installation.
- Rebooted into the installed operating system.

### Result

Ubuntu Server installed successfully and accepted
local user authentication.

---

## 9. Phase 07: System Resource Validation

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

### Observed Results

| Test | Result |
| --- | --- |
| Administrative User | labadmin |
| Hostname | lab-ubuntu-01 |
| Operating System | Ubuntu 24.04.5 LTS |
| Architecture | aarch64 |
| Kernel | 6.8.0-155-generic |
| Logical CPUs | 2 |
| Usable Memory | Approximately 1.9 GiB |
| Swap | 2 GiB |
| Administrative Access | Verified |

### Result

The installed operating system recognized its
allocated resources and administrative privileges.

---

## 10. Phase 08: Storage and LVM Assessment

### Commands

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

### Observed Storage Layout

| Component | Approximate Capacity |
| --- | --- |
| Virtual Disk | 30 GiB |
| EFI Partition | 1 GiB |
| Boot Partition | 2 GiB |
| LVM Physical Volume | 26.9 GiB |
| Root Logical Volume | 13.47 GiB |
| Free Volume Group Capacity | 13.47 GiB |

### Observation

The root logical volume occupied only part
of the available volume group.

### Decision

Preserve the remaining volume group capacity
for future LVM expansion exercises.

No logical volume resizing was performed.

### Result

Storage configuration successfully validated.

---

## 11. Phase 09: Network Validation

### Commands

```bash
ip -br addr
ip route
resolvectl status
ping -c 4 192.168.64.1
ping -c 4 1.1.1.1
getent hosts ubuntu.com
curl -I https://ubuntu.com
```

### Observed Configuration

| Component | Result |
| --- | --- |
| Guest Interface | enp0s1 |
| Guest IPv4 Address | 192.168.64.2/24 |
| Default Gateway | 192.168.64.1 |
| Observed DNS Server | 192.168.64.1 |
| Address Assignment | DHCP |

### Validation Results

- Network interface operational.
- Default route present.
- Gateway reachable.
- External IP reachable.
- DNS resolution functional.
- HTTPS connectivity functional.
- Ping tests completed with 0% packet loss.

### Result

Network connectivity passed validation.

Inbound accessibility from external networks
was not independently tested.

---

## 12. Phase 10: SSH Remote Administration

### Initial Service Inspection

```bash
systemctl status ssh.service --no-pager
systemctl status ssh.socket --no-pager
sudo ss -tlnp
```

### Observation

The SSH socket was enabled and actively listening
on TCP port 22.

Ubuntu used systemd socket activation.

An inactive SSH service before an incoming connection
did not indicate that the SSH socket was unavailable.

### Host Identity Verification

```bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

The server's ED25519 fingerprint was compared with
the fingerprint presented by the SSH client.

The fingerprints matched.

### Remote Connection

Executed from the macOS host:

```bash
ssh labadmin@192.168.64.2
```

### Troubleshooting Event

An initial connection closed before authentication
was completed.

Diagnostic activities included:

- Reviewing SSH socket status.
- Inspecting service logs.
- Comparing host fingerprints.
- Using verbose SSH diagnostics.
- Verifying the execution environment.

```bash
ssh -v labadmin@192.168.64.2
```

A later diagnostic command was executed inside
an existing SSH session, unintentionally initiating
a nested connection back into the Ubuntu server.

The current execution environment was identified
using:

```bash
whoami
hostname
uname -s
echo "$SSH_CONNECTION"
```

### Verified Session Output

```text
labadmin
lab-ubuntu-01
Linux
192.168.64.1 49154 192.168.64.2 22
```

### Outcome

Successful remote administration was confirmed.

The nested SSH connection was canceled.

The precise cause of the earlier connection
closure was not conclusively established.

No SSH reinstallation or unnecessary configuration
changes were performed.

---

## 13. Phase 11: Package Management

### Assessment

```bash
sudo apt update
apt list --upgradable
```

Available package upgrades: 45.

### Pre-Deployment Simulation

```bash
sudo apt upgrade --simulate
```

Observed result:

```text
45 upgraded, 0 newly installed,
0 to remove and 0 not upgraded.
```

### Deployment

```bash
sudo apt upgrade
```

The proposed changes were manually reviewed
and approved.

### Post-Deployment Verification

```bash
sudo apt update
apt list --upgradable
```

### Results

| Metric | Result |
| --- | --- |
| Packages Upgraded | 45 |
| New Packages | 0 |
| Removed Packages | 0 |
| Downloaded Data | 36.6 MB |
| Remaining APT Updates | 0 |

### Observed Warning

```text
/var/lib/dpkg/info/apparmor.postinst: 148:
[: Illegal number: yes
```

The upgrade continued and AppArmor profile
reloading was attempted.

Several service restarts were deferred.

Existing login sessions were also identified
as using outdated binaries.

### Decision

Perform a controlled reboot to establish a
consistent post-maintenance environment.

---

## 14. Phase 12: Post-Maintenance Verification

### Controlled Reboot

```bash
sudo reboot
```

The active SSH connection disconnected as expected.

The remote connection was successfully re-established
following startup.

### Validation Commands

```bash
uptime
uname -r
systemctl --failed --no-pager
sudo aa-status
```

### Observed Results

| Test | Result |
| --- | --- |
| System Reboot | Successful |
| SSH Reconnection | Successful |
| Failed System Units | 0 |
| Running Kernel | 6.8.0-155-generic |
| AppArmor Module | Loaded |
| Loaded AppArmor Profiles | 117 |
| Enforce Mode Profiles | 23 |
| Complain Mode Profiles | 4 |
| Unconfined Mode Profiles | 90 |

### AppArmor Warning Follow-Up

AppArmor was operational following reboot.

The earlier installation warning did not appear
to prevent the module or profiles from loading.

The underlying cause of the script warning
remained unverified.

---

## 15. Phase 13: Initial Security Assessment

### Firewall and Network Exposure

```bash
sudo ufw status verbose
sudo nft list ruleset
sudo ss -tulnp
sudo ss -tnp state established
```

Observed results:

- UFW inactive.
- No nftables rules returned.
- Eight listening or bound socket entries.
- One expected established SSH connection.
- SSH listening on all IPv4 and IPv6 interfaces.

### System Service Inventory

```bash
systemctl list-units --type=service \
    --state=running --no-pager
```

Eighteen running services were identified.

Potentially unnecessary services were recorded
for future dependency and necessity assessment.

### Identity and Access Assessment

```bash
id
getent group sudo
awk -F: '$3 >= 1000 && $3 < 60000 {
    print $1, $3, $6, $7
}' /etc/passwd
```

One regular local user account was identified
within the inspected UID range.

Administrative group membership was verified.

LXD group membership was recorded for further
privilege assessment.

### SSH Security Assessment

```bash
sudo sshd -T | grep -E \
'^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication|permitemptypasswords|maxauthtries|maxsessions|x11forwarding|allowtcpforwarding|loglevel|usepam) '
```

Password authentication, root non-password access
and forwarding capabilities were identified
for future hardening.

### Authentication Log Review

```bash
sudo journalctl -u ssh.service -n 50 --no-pager
last -a | head -15
```

Two successful password-based SSH authentication
events were identified in the collected log excerpt.

### Time Synchronization

```bash
timedatectl status
```

The server clock was synchronized through NTP.

The operating system used UTC.

### Automatic Updates

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Automatic package-list refresh and unattended
upgrade configuration were verified.

Scheduled upgrade execution was not independently
tested.

### Package Database Checks

```bash
sudo dpkg --audit
sudo apt-get check
```

No package database or dependency problems
were reported.

### Assessment Outcome

Eleven configuration and maintenance findings
were documented.

No firewall, SSH or service hardening changes
were implemented during this assessment.

---

## 16. Verified Security Event Timeline

The following timestamps were obtained from
recorded system events and command output.

All times are UTC on December 12, 2026.

| Time | Observed Event |
| --- | --- |
| 17:46 | Initial recorded system boot |
| 18:23:56 | SSH service started |
| 18:33:46 | SSH service stopped during shutdown |
| 22:52 | System restarted |
| 23:04:22 | SSH service started |
| 23:04:33 | Successful SSH authentication |
| 23:11:45 | SSH service restarted during maintenance |
| 23:17:31 | Controlled reboot initiated |
| 23:17:59 | SSH service restarted |
| 23:18:08 | Successful post-reboot SSH authentication |
| 23:32:48 | Synchronized system time verified |
| 23:35:48 | Controlled shutdown initiated |

The timeline represents selected observed events,
not a complete forensic reconstruction.

---

## 17. Phase 14: Recovery Snapshot

### Objective

Preserve the validated system disk state
before future security configuration changes.

### Controlled Shutdown

```bash
sudo shutdown -h now
```

The virtual machine was confirmed powered off
in the UTM management interface.

### Snapshot Creation

| Field | Result |
| --- | --- |
| VM | LAB-UBUNTU-01 |
| Snapshot Date | December 12, 2026 |
| Snapshot Creation Time | Approximately 4:36 PM MST |
| Snapshot Type | Disks Only |
| VM State | Not Running |
| Restore Option | Available |

### Result

A powered-off baseline disk snapshot was
successfully created.

Snapshot restoration was not tested.

---

## 18. Phase 15: Local VM Backup

### Objective

Preserve a separate local copy of the complete
virtual machine package.

### Activities

- Located the original VM using UTM's Show in Finder action.
- Verified the original package size.
- Checked available host storage.
- Copied the powered-off VM package.
- Stored the copy in the dedicated backup directory.
- Corrected a duplicate filename extension.

### Backup Inventory

| Field | Result |
| --- | --- |
| Original Package | LAB-UBUNTU-01.utm |
| Backup Package | LAB-UBUNTU-01-BASELINE-2026-12-12.utm |
| Original Reported Size | 5.62 GB |
| Backup Reported Size | 5.62 GB |
| Backup Allocated Space | Approximately 5.2 GiB |
| Available Host Storage | 45 GiB reported by df |

### Filename Correction

The backup initially had a duplicated .utm
extension.

The backup was renamed using mv with the
no-overwrite option.

The original virtual machine was preserved.

### Result

The separate local VM backup was successfully
created.

---

## 19. Phase 16: Backup Content Verification

### Objective

Confirm that the compared contents of the
backup match the original virtual machine.

### Verification Method

Recursive file comparison from macOS Terminal.

The command below uses variables to represent
the original and backup package locations.

```bash
diff -qr "$SOURCE_VM" "$BACKUP_VM"
echo "Verification exit code: $?"
```

### Troubleshooting

The backup path was initially entered without
a command.

The shell attempted to execute the package
and returned exit code 126.

The correct comparison command was subsequently
executed.

macOS also requested permission for Terminal
to access protected application data.

The permission was approved for the authorized
backup comparison.

### Verified Result

```text
Verification exit code: 0
```

### Outcome

No differences were detected in the compared
directory entries and file contents.

### Limitations

- Full VM bootability was not independently tested.
- Complete metadata equivalence was not established.
- Snapshot restoration was not tested.
- External backup storage was not implemented.
- Both copies reside on the same physical host.

---

## 20. Troubleshooting Register

| ID | Issue | Resolution or Outcome |
| --- | --- | --- |
| T-001 | Initial SSH connection closure | Remote access subsequently established; original cause unverified |
| T-002 | Nested SSH connection | Identified current execution environment and canceled nested connection |
| T-003 | AppArmor installation warning | Verified module and profile status after reboot |
| T-004 | Deferred service restarts | Performed controlled reboot |
| T-005 | Duplicate backup extension | Corrected filename without overwriting original |
| T-006 | Shell exit code 126 | Corrected command syntax |
| T-007 | macOS application data permission | Approved access for local backup comparison |

---

## 21. Change Management Summary

| Change | Validation |
| --- | --- |
| UTM Installation | Virtual machine successfully deployed |
| Ubuntu Installation | Successful startup and authentication |
| OpenSSH Installation | Remote administration verified |
| Package Upgrade | 45 packages upgraded; no remaining APT upgrades |
| Controlled Reboot | Successful SSH reconnection |
| Recovery Snapshot | Created and visible in UTM |
| Local VM Backup | Created and recursively compared |

Configuration changes were limited to the
authorized laboratory environment.

Security hardening was intentionally deferred
until the initial baseline was documented.

---

## 22. Outstanding Actions

- [ ] Publish sanitized supporting evidence.
- [ ] Confirm formal host hardware clearance.
- [ ] Authenticate installation checksum signatures in a future exercise.
- [ ] Perform independent backup restoration testing.
- [ ] Create an external backup.
- [ ] Review macOS Terminal application data permissions.
- [ ] Establish SSH key-based user authentication.
- [ ] Configure and validate the guest firewall.
- [ ] Review unnecessary services and privileges.
- [ ] Complete Linux server hardening in LAB-005.

---

## 23. Implementation Conclusion

LAB-001 established a functional Ubuntu Server
laboratory using ARM64 virtualization.

System resources, storage, network connectivity,
remote administration and package management were
successfully validated.

An initial security assessment documented
configuration findings before remediation.

A powered-off recovery snapshot and a separate
local VM backup were created.

The backup content comparison completed with
exit code zero.

The technical implementation was completed
on December 12, 2026.

## Related Documentation

- [LAB-001 Technical Report](./README.md)
- [Laboratory Architecture](./architecture.md)
- [Home Lab Overview](../README.md)
- [Independent Project Roadmap](../../01-learning-roadmap/project-roadmap.md)

---

Author: hethics

Document version: 1.0
