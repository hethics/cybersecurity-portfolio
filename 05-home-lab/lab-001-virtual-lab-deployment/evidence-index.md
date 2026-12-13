# LAB-001 — Technical Evidence Index

## Project Information

| Field | Value |
|---|---|
| Project ID | LAB-001 |
| Project Name | Virtual Lab Deployment |
| Author | hethics |
| Deployment Date | December 12, 2026 |
| Evidence Preparation Date | December 13, 2026 |
| Target System | LAB-UBUNTU-01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Total Evidence Files | 28 |
| Screenshot Evidence | 20 |
| Text-Based Evidence | 8 |
| Integrity Algorithm | SHA-256 |

## 1. Host Infrastructure and Installation

| ID | Description | Evidence |
|---|---|---|
| E-001 | Host hardware specifications | [Screenshot](screenshots/E-001-host-hardware.png) |
| E-002 | Ubuntu ISO SHA-256 verification | [Screenshot](screenshots/E-002-iso-sha256-verification.png) |
| E-003A | Virtual machine resource allocation | [Screenshot](screenshots/E-003A-vm-resource-allocation.png) |
| E-003B | Virtual machine creation | [Screenshot](screenshots/E-003B-vm-creation.png) |
| E-003C | Virtual network configuration | [Screenshot](screenshots/E-003C-vm-network-configuration.png) |
| E-004A | Ubuntu installation selection | [Screenshot](screenshots/E-004A-ubuntu-installation-selection.png) |
| E-004B | Repository mirror validation | [Screenshot](screenshots/E-004B-repository-mirror-validation.png) |
| E-004C | Ubuntu installation completion | [Screenshot](screenshots/E-004C-ubuntu-installation-complete.png) |
| E-004D | Successful initial system login | [Screenshot](screenshots/E-004D-successful-initial-login.png) |

## 2. System Resources and Storage

| ID | Description | Evidence |
|---|---|---|
| E-005 | System resource validation | [Screenshot](screenshots/E-005-system-resource-validation.png) |
| E-006A | LVM storage provisioning | [Screenshot](screenshots/E-006A-lvm-storage-provisioning.png) |
| E-006B | Filesystem and LVM validation | [Screenshot](screenshots/E-006B-filesystem-lvm-validation.png) |

## 3. Network Connectivity and Remote Access

| ID | Description | Evidence |
|---|---|---|
| E-007A | DHCP configuration | [Screenshot](screenshots/E-007A-dhcp-configuration.png) |
| E-007B | Network connectivity validation | [Screenshot](screenshots/E-007B-network-connectivity-validation.png) |
| E-008A | SSH host identity verification | [Screenshot](screenshots/E-008A-ssh-host-identity-verification.png) |
| E-008B | SSH connection troubleshooting | [Screenshot](screenshots/E-008B-ssh-connection-troubleshooting.png) |
| E-009 | Successful remote SSH session | [Screenshot](screenshots/E-009-successful-ssh-session.png) |

## 4. System Maintenance and Security Baseline

| ID | Description | Evidence |
|---|---|---|
| E-010 | Package assessment and upgrade simulation | [Text](evidence/E-010-package-assessment.txt) |
| E-011 | Package upgrade results | [Text](evidence/E-011-package-upgrade-results.txt) |
| E-012 | Post-reboot system validation | [Text](evidence/E-012-post-reboot-validation.txt) |
| E-013 | Firewall and network exposure assessment | [Text](evidence/E-013-firewall-network-exposure.txt) |
| E-014 | Running system service inventory | [Text](evidence/E-014-system-service-inventory.txt) |
| E-015 | User identity and SSH configuration | [Text](evidence/E-015-identity-ssh-configuration.txt) |
| E-016 | Authentication and login history | [Text](evidence/E-016-authentication-login-history.txt) |
| E-017 | Time synchronization and automatic updates | [Screenshot](screenshots/E-017-time-and-automatic-updates.png) |

## 5. Recovery and Backup

| ID | Description | Evidence |
|---|---|---|
| E-018 | Baseline virtual machine snapshot | [Screenshot](screenshots/E-018-baseline-snapshot.png) |
| E-019 | Local virtual machine backup | [Screenshot](screenshots/E-019-local-backup.png) |
| E-020 | Backup content comparison | [Text](evidence/E-020-backup-content-comparison.txt) |

## 6. Evidence Handling Methodology

The following controls were applied during evidence preparation:

- Preservation of 48 original screenshots in private storage.
- Selection of 20 screenshots for public documentation.
- Manual redaction and cropping of sensitive information.
- Programmatic image rendering using macOS sips and JavaScript.
- Binary PNG metadata inspection using Perl.
- Removal of EXIF and embedded ICC profile chunks.
- Independent verification of retained PNG chunks.
- Final local visual privacy inspection.
- Preparation of eight reconstructed technical evidence summaries.
- SHA-256 hashing of all 28 publication evidence files.
- Successful verification of all 28 evidence hashes.

Original screenshots and virtual machine backups are not included
in the public repository.

## 7. Evidence Integrity

The SHA-256 manifest is available here:

[SHA256SUMS](SHA256SUMS)

Verification command:

```bash
shasum -a 256 -c SHA256SUMS
```

Run the command from the directory containing the manifest.

Recorded verification results:

- Evidence files verified: 28
- Integrity failures: 0
- Verification exit code: 0

Manifest SHA-256 fingerprint:

`67970da23b7c98e849caef87524412b3b3208b97fe2ae63e0b2e48af04682c76`

## 8. Evidence Limitations

- Published screenshots are sanitized derivatives, not originals.
- Text evidence consists of reconstructed summaries of observed results,
  not original raw terminal logs.
- Hash verification establishes consistency with the recorded manifest,
  not independent authenticity or forensic chain of custody.
- The manifest covers the 28 evidence files, not this index or the
  manifest itself.
- The Ubuntu ISO checksum was compared against the published checksum;
  the checksum manifest signature was not independently authenticated.
- The virtual machine backup was verified by content comparison.
- Backup restoration was not tested.
- The backup resides on the same physical host.
- The security baseline records observed configuration and does not
  represent a fully hardened operating system.

## 9. Related Projects

- LAB-002 — Linux System Administration
- LAB-003 — Data Integrity and Cryptography
- LAB-004 — Network Traffic Analysis
- LAB-005 — Linux Server Hardening

---
Maintained by hethics.
