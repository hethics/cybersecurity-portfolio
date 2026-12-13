# LAB-001 | Virtual Lab Deployment

![Status](https://img.shields.io/badge/Deployment-Complete-success)
![Platform](https://img.shields.io/badge/Platform-Ubuntu%20Server-orange)
![Architecture](https://img.shields.io/badge/Architecture-ARM64-blue)
![Evidence](https://img.shields.io/badge/Evidence-28%20Verified-success)

## Project Overview

This project establishes a controlled virtual infrastructure
for hands-on cybersecurity training, Linux administration,
network analysis, system hardening and security operations.

The project covers virtual machine deployment, operating
system installation, network validation, remote administration,
system maintenance, security baseline assessment, backup
verification and technical evidence documentation.

| Field | Details |
|---|---|
| Project ID | LAB-001 |
| Author | hethics |
| Deployment Date | December 12, 2026 |
| Documentation Date | December 13, 2026 |
| Status | Deployment completed |
| Environment | Personal cybersecurity home lab |
| Hypervisor | UTM / QEMU |
| Guest Operating System | Ubuntu Server 24.04.5 LTS |

## 1. Project Objectives

- Establish a functional ARM64 virtual laboratory.
- Verify operating system installation media integrity.
- Deploy and configure Ubuntu Server.
- Validate system resources and storage.
- Establish network and internet connectivity.
- Configure and validate secure remote administration.
- Apply available operating system updates.
- Assess the initial security configuration.
- Establish a recovery baseline.
- Document and verify technical evidence.

## 2. Laboratory Architecture

    Apple MacBook Pro M2
    |
    +-- macOS Tahoe 26.5.1
        |
        +-- UTM / QEMU
            |
            +-- Shared Virtual Network
                |   192.168.64.0/24
                |   Gateway: 192.168.64.1
                |
                +-- LAB-UBUNTU-01
                    Ubuntu Server 24.04.5 LTS
                    IPv4: 192.168.64.2
                    SSH: TCP/22
                    CPU: 2 virtual cores
                    RAM: 2 GiB
                    Storage: 30 GiB

### Host Hardware

| Component | Specification |
|---|---|
| Hardware | MacBook Pro 13-inch, M2, 2022 |
| Processor | Apple M2 |
| CPU Cores | 8 |
| Unified Memory | 8 GB |
| Operating System | macOS Tahoe 26.5.1 |

[Host hardware evidence](screenshots/E-001-host-hardware.png)

### Virtual Machine Configuration

| Component | Configuration |
|---|---|
| VM Name | LAB-UBUNTU-01 |
| Hostname | lab-ubuntu-01 |
| Architecture | ARM64 / aarch64 |
| Virtualization Backend | QEMU |
| Hardware Virtualization | Enabled |
| CPU Allocation | 2 cores |
| Memory Allocation | 2048 MiB |
| Virtual Storage | 30 GiB |
| Network Mode | Shared Network |
| Network Adapter | VirtIO |
| Shared Directory | Disabled |

![Virtual machine configuration](screenshots/E-003A-vm-resource-allocation.png)

## 3. Installation Media Integrity

Ubuntu Server installation media was obtained from
the official Ubuntu distribution infrastructure.

Installation image:

    ubuntu-24.04.5-live-server-arm64.iso

SHA-256 digest:

    f12484464c7d4d73e2167e0a7dbda1e669f8fae9bcf778dc0944937034b320cb

The calculated digest matched the corresponding
entry in the published Ubuntu SHA256SUMS file.

Result: PASS

The checksum manifest signature was not independently
authenticated. This establishes checksum consistency,
not independent verification of publisher authenticity.

[ISO integrity evidence](screenshots/E-002-iso-sha256-verification.png)

## 4. Operating System Deployment

Ubuntu Server was installed using the standard
server installation option.

Configuration included:

- DHCP-based network configuration.
- Validated Ubuntu repository mirror.
- Guided LVM storage provisioning.
- OpenSSH server installation.
- Dedicated administrative laboratory account.
- No additional optional server snaps.

The system successfully booted and accepted
local authentication after installation.

[Installation completion](screenshots/E-004C-ubuntu-installation-complete.png)

## 5. System Resource Validation

| Component | Observed Result |
|---|---|
| Operating System | Ubuntu 24.04.5 LTS |
| Kernel | 6.8.0-155-generic |
| Architecture | aarch64 |
| Available CPU Cores | 2 |
| Guest Memory | Approximately 1.9 GiB |
| Swap | 2 GiB |
| Virtual Disk | 30 GiB |
| LVM Root Logical Volume | Approximately 13.47 GiB |
| Unallocated LVM Capacity | Approximately 13.47 GiB |
| Administrative Access | Verified using sudo |

The unused LVM capacity was intentionally retained
for future storage administration exercises.

### Validation Commands

    whoami
    hostname
    cat /etc/os-release
    uname -a
    free -h
    nproc
    sudo whoami
    lsblk
    df -h
    sudo pvs
    sudo vgs
    sudo lvs

[System resource evidence](screenshots/E-005-system-resource-validation.png)

[Storage and LVM evidence](screenshots/E-006B-filesystem-lvm-validation.png)

## 6. Network Connectivity

| Component | Observed Configuration |
|---|---|
| Network Interface | enp0s1 |
| Guest IPv4 | 192.168.64.2/24 |
| Default Gateway | 192.168.64.1 |
| DNS Resolution | Functional |
| Gateway Connectivity | 0% packet loss |
| External IPv4 Connectivity | 0% packet loss |
| HTTPS Connectivity | Successful |

### Validation Commands

    ip -br addr
    ip route
    resolvectl status
    ping -c 4 192.168.64.1
    ping -c 4 1.1.1.1
    getent hosts ubuntu.com
    curl -I https://ubuntu.com

[Network validation evidence](screenshots/E-007B-network-connectivity-validation.png)

## 7. Secure Remote Administration

OpenSSH was configured and validated for
remote administration from the macOS host.

The SSH server host fingerprint was verified
before establishing the trusted connection.

A successful authenticated SSH session was
established using the laboratory administrator account.

    ssh labadmin@192.168.64.2

SSH connectivity was also verified after reboot.

### Troubleshooting

The initial SSH connection closed before password
authentication. A subsequent connection succeeded.

The precise cause of the initial connection closure
was not independently established.

[SSH identity verification](screenshots/E-008A-ssh-host-identity-verification.png)

[SSH troubleshooting evidence](screenshots/E-008B-ssh-connection-troubleshooting.png)

![Successful remote session](screenshots/E-009-successful-ssh-session.png)

## 8. Operating System Maintenance

| Validation | Observed Result |
|---|---|
| Available upgrades before maintenance | 45 |
| Available upgrades after maintenance | 0 |
| System reboot | Successful |
| SSH reconnection | Successful |
| Failed systemd units | 0 |
| dpkg audit | No issues reported |
| APT dependency check | No errors |
| Automatic updates | Enabled |
| Time synchronization | Active |

The update count represents available upgrades before
and after maintenance, not a verified transaction count.

[Package upgrade evidence](evidence/E-011-package-upgrade-results.txt)

[Post-reboot validation](evidence/E-012-post-reboot-validation.txt)

## 9. Security Baseline Assessment

An initial security assessment was performed
without applying the planned hardening controls.

| Security Control | Baseline Observation |
|---|---|
| AppArmor | Loaded |
| AppArmor Profiles | 117 |
| Enforce Mode | 23 profiles |
| Complain Mode | 4 profiles |
| Unconfined Mode | 90 profiles |
| UFW Firewall | Inactive |
| nftables | No rules reported |
| SSH Port | TCP/22 |
| SSH Password Authentication | Enabled |
| SSH Public-Key Authentication | Enabled |
| SSH Root Login Policy | without-password |
| SSH Empty Passwords | Disabled |
| X11 Forwarding | Enabled |
| TCP Forwarding | Enabled |
| Running System Services | 18 |

### Security Improvement Register

| ID | Finding | Planned Action |
|---|---|---|
| F-001 | Guest firewall inactive | Configure and validate firewall rules |
| F-002 | SSH password authentication enabled | Establish key-based authentication |
| F-003 | Root SSH policy permits public-key login | Review and restrict root login |
| F-004 | X11 and TCP forwarding enabled | Disable unnecessary forwarding |
| F-005 | Running services require review | Assess necessity and reduce exposure |
| F-006 | Guest disk encryption not configured | Assess encryption requirements |

These findings represent baseline configuration
observations, not confirmed vulnerabilities or
evidence of compromise.

The shared virtual network does not independently
establish public internet exposure.

Hardening activities are deferred to LAB-005.

[Firewall assessment](evidence/E-013-firewall-network-exposure.txt)

[Service inventory](evidence/E-014-system-service-inventory.txt)

[SSH security configuration](evidence/E-015-identity-ssh-configuration.txt)

[Authentication history](evidence/E-016-authentication-login-history.txt)

## 10. Recovery Baseline

A powered-off virtual machine snapshot was created
after installation, maintenance and validation.

A separate local copy of the UTM virtual machine
package was also created.

Backup:

    LAB-UBUNTU-01-BASELINE-2026-12-12.utm

The original and backup directories were compared
recursively using diff -qr.

Verification exit code: 0

No file content differences were reported.

### Recovery Limitations

- Backup resides on the same physical host.
- Independent external backup was not established.
- Restoration testing has not been performed.
- Content comparison does not verify every
  filesystem metadata attribute.

[Snapshot evidence](screenshots/E-018-baseline-snapshot.png)

[Local backup evidence](screenshots/E-019-local-backup.png)

[Backup comparison results](evidence/E-020-backup-content-comparison.txt)

## 11. Technical Evidence and Integrity

The project includes 28 supporting evidence files:

- 20 sanitized screenshots.
- 8 reconstructed technical evidence summaries.

Evidence preparation included:

- Preservation of 48 original screenshots.
- Manual cropping and redaction.
- Programmatic image flattening.
- Binary PNG metadata analysis.
- EXIF and ICC profile removal.
- Retained image chunk integrity verification.
- SHA-256 evidence hashing.
- Documentation link validation.

All 28 publication evidence files passed
SHA-256 integrity verification.

All 28 evidence documentation links were
validated successfully.

### Evidence Resources

- [Complete Technical Evidence Index](evidence-index.md)
- [SHA-256 Integrity Manifest](SHA256SUMS)
- [Screenshot Evidence](screenshots/)
- [Text-Based Technical Evidence](evidence/)

### Verify Evidence Integrity

Run from the project directory:

    shasum -a 256 -c SHA256SUMS

Recorded result:

    Evidence files verified: 28
    Integrity failures: 0
    Verification exit code: 0

The manifest verifies consistency with the recorded
hashes. It does not independently establish original
authenticity or forensic chain of custody.

Original screenshots, installation media and
virtual machine packages remain private.

## 12. Tools and Technologies

| Category | Technologies |
|---|---|
| Virtualization | UTM, QEMU, ARM64 |
| Operating Systems | macOS, Ubuntu Server |
| Administration | Bash, Zsh, sudo, systemd, APT |
| Storage | LVM, lsblk, df |
| Networking | TCP/IP, DHCP, DNS, SSH, ICMP |
| Security | AppArmor, UFW, nftables, OpenSSH |
| Logging | journalctl, last |
| Cryptography | SHA-256, SSH host fingerprints |
| Automation | Shell scripting, Perl, JavaScript |
| Evidence Processing | Preview, sips, PNG chunk analysis |
| Recovery | UTM snapshots, VM backups, diff |
| Documentation | Markdown, GitHub |

## 13. Lessons Learned

- Installation media integrity and publisher
  authenticity are separate verification objectives.
- Virtual disk capacity is not necessarily equal
  to allocated filesystem capacity.
- A successful SSH connection requires both
  network availability and authentication.
- An active service does not automatically
  indicate a security vulnerability.
- A functioning system is not necessarily
  a hardened system.
- Visual redaction does not automatically
  remove embedded image metadata.
- Successful processing must be followed by
  independent verification.
- Local backups are not substitutes for
  independent disaster recovery storage.

## 14. Project Outcome

LAB-001 established a functioning virtual
infrastructure suitable for subsequent controlled
cybersecurity exercises.

Operating system deployment, connectivity,
remote administration, package maintenance,
security baseline assessment and local recovery
preparation were completed.

Security improvements remain documented for
subsequent implementation.

## 15. Next Projects

| Project | Focus |
|---|---|
| LAB-002 | Linux System Administration |
| LAB-003 | Data Integrity and Cryptography |
| LAB-004 | Network Traffic Analysis |
| LAB-005 | Linux Server Hardening |

---

Maintained by hethics.

All activities were performed within a personally
controlled cybersecurity laboratory environment.
