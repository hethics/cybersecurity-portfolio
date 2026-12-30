
# Independent Cybersecurity Home Lab

## Mission

Design, implement and maintain an independent virtual
laboratory for developing practical information
technology, cybersecurity, infrastructure and
security engineering skills.

The laboratory supports hands-on development in
Linux administration, networking, cryptography,
defensive security, security operations, incident
investigation and infrastructure engineering.

## Current Status

**Operational — Infrastructure Foundation Established**

- Initial virtual laboratory deployed.
- Ubuntu Server installed and operational.
- Secure remote administration established through SSH.
- System, storage and network configurations validated.
- Initial package upgrades completed.
- Initial security baseline documented.
- Recovery snapshot created.
- Local virtual machine backup created and verified.
- LAB-001 implementation, testing and documentation completed.
- LAB-001 published and independently verified against local SHA-256 checksums.

## Host Hardware

| Component | Specification |
| --- | --- |
| Host Computer | MacBook Pro 13-inch, 2022 |
| Processor | Apple M2 |
| Architecture | ARM64 |
| CPU Cores | 8 |
| Unified Memory | 8 GB |
| Host Operating System | macOS Tahoe 26.5.1 |
| Virtualization Platform | UTM |
| Virtualization Engine | QEMU 10.0 ARM |
| Hardware Virtualization | Enabled |

## Technical Environment

| Component | Technology | Status |
| --- | --- | --- |
| Host Computer | MacBook Pro M2 | Assessed |
| Virtualization | UTM / QEMU | Operational |
| Linux Server | Ubuntu Server 24.04.5 LTS | Operational |
| Virtual Networking | UTM Shared Network | Operational |
| Remote Administration | OpenSSH | Operational |
| Storage Management | Linux LVM | Validated |
| Application Access Control | AppArmor | Operational |
| Firewall | UFW / nftables | Assessed — Hardening Planned |
| Package Management | APT | Operational |
| Automatic Updates | Unattended Upgrades | Configured |
| System Logging | rsyslog / systemd-journald | Operational |
| Time Synchronization | NTP / UTC | Validated |
| Recovery | UTM Snapshot and Local Backup | Verified Copy |
| Windows Endpoint | Windows ARM64 | Planned |
| Network Analysis | Wireshark | Planned |
| Network Discovery | Nmap | Planned |
| Windows Telemetry | Sysmon | Planned |
| Security Monitoring | Wazuh | Planned |
| Security Testing | Kali Linux | Future |
| Automation | Bash, Python, PowerShell | In Development |

Future software selections and deployment strategies
will depend on ARM64 compatibility and available
system resources.

## Deployed Virtual Machines

### LAB-UBUNTU-01

| Component | Specification |
| --- | --- |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Distribution | Noble Numbat |
| Architecture | ARM64 / aarch64 |
| Kernel at Deployment | 6.8.0-155-generic |
| Virtual CPUs | 2 |
| Allocated Memory | 2 GiB |
| Virtual Disk | 30 GiB |
| Storage Configuration | LVM |
| Swap | 2 GiB |
| Network Mode | Shared Network |
| Remote Administration | SSH |
| SSH Port | TCP 22 |
| System Time Zone | UTC |
| Deployment Status | Operational |

## Current Laboratory Architecture

```mermaid
flowchart TD
    A[MacBook Pro M2 Host]
    A --> B[UTM / QEMU ARM64]
    A --> T[macOS Terminal]

    B --> C[Shared Virtual Network]
    C --> D[LAB-UBUNTU-01]

    T -->|SSH - TCP 22| D

    D --> E[Ubuntu Server 24.04 LTS]
    E --> F[Linux LVM Storage]
    E --> G[AppArmor]
    E --> H[System and Authentication Logs]
    E --> I[APT Package Management]

    D --> J[Baseline Disk Snapshot]
    D -.-> K[Separate Local VM Backup]
```

The current environment consists of one operational
Ubuntu Server virtual machine administered remotely
from the macOS host through SSH.

Additional systems will be introduced incrementally.

## Proposed Future Architecture

```mermaid
flowchart TD
    A[MacBook Pro Host] --> B[UTM Virtualization]
    B --> C[Controlled Virtual Network]

    C --> D[Ubuntu Server]
    C --> E[Windows Endpoint]
    C --> F[Security Monitoring Platform]
    C --> G[Kali Linux]

    D -.-> F
    E -.-> F
```

This diagram represents the planned future architecture.

Windows endpoints, centralized security monitoring
and security testing systems have not yet been deployed.

Deployment will be subject to hardware capacity,
software compatibility and appropriate network isolation.

## Initial Security Baseline

The following controls and configurations were
evaluated during the initial laboratory deployment.

| Security Control | Initial Assessment |
| --- | --- |
| Installation Media Integrity | SHA-256 comparison passed |
| Package Updates | 45 available upgrades before maintenance; 0 remaining at verification. |
| Remaining APT Updates | None at validation |
| Package Database | No problems reported |
| Failed System Services | None reported |
| SSH Host Identity | ED25519 fingerprint verified |
| Remote Authentication | Successful |
| Application Access Control | AppArmor operational |
| Host Firewall | Inactive — remediation planned |
| SSH Password Authentication | Enabled — remediation planned |
| Root SSH Access | Restricted to permitted non-password authentication |
| Network Exposure | Listening ports inspected |
| Administrative Privileges | Assessed |
| Authentication Logs | Reviewed |
| Automatic Updates | Configured |
| Time Synchronization | Verified |
| Recovery Snapshot | Created |
| Local Backup | Created |
| Backup Content Comparison | Passed — exit code 0 |

Security configuration findings will be investigated
and addressed during LAB-005: Linux Server Hardening.

The initial assessment represents a configuration
baseline rather than a certification of system security.

## Recovery and Backup Strategy

The laboratory maintains a recoverable baseline
to support safe experimentation and future
security configuration changes.

| Recovery Control | Status |
| --- | --- |
| Powered-Off Disk Snapshot | Created |
| Separate Local VM Backup | Created |
| Recursive Backup Content Comparison | Passed |
| External Storage Backup | Planned |
| Snapshot Restoration Testing | Planned |
| Full Backup Recovery Testing | Planned |

The snapshot and local backup currently reside
on the same physical host.

Backup content comparison detected no differences
between the original virtual machine package and
its backup.

Full restoration testing remains a separate
future exercise.

## Development Phases

### Phase 1: Infrastructure Foundations — In Progress

- [x] Host hardware assessment
- [x] Virtualization platform deployment
- [x] Installation media integrity verification
- [x] Linux server deployment
- [x] Virtual networking
- [x] SSH remote administration
- [x] Storage and resource validation
- [x] Initial patch management
- [x] Initial security baseline
- [x] Recovery snapshot
- [x] Local backup verification
- [ ] Advanced Linux system administration
- [ ] Network traffic analysis
- [ ] Cryptography exercises

### Phase 2: Endpoint Security — Planned

- Windows deployment
- User administration
- Privilege management
- System hardening
- Firewall configuration
- SSH key-based authentication
- Endpoint security logging
- Windows telemetry

### Phase 3: Security Operations — Planned

- Centralized security monitoring
- SIEM deployment
- Security event correlation
- Threat detection
- Incident investigation
- Detection engineering
- Security reporting

### Phase 4: Advanced Development — Planned

- Authorized security testing
- Digital forensics
- Infrastructure automation
- Cloud security
- Advanced detection engineering
- AI security

## Project Documentation

| ID | Project | Status |
| --- | --- | --- |
| LAB-001 | [Virtual Lab Deployment](./lab-001-virtual-lab-deployment/README.md) | Completed and Documented |
| LAB-002 | Linux System Administration | In Progress — 30.8% |
| LAB-003 | Data Integrity and Cryptography | Planned |
| LAB-004 | Network Traffic Analysis | Planned |
| LAB-005 | Linux Server Hardening | Planned |
| LAB-006 | Windows Endpoint Administration | Planned |
| LAB-007 | Network Discovery | Planned |
| LAB-008 | Security Log Analysis | Planned |
| LAB-009 | SIEM Deployment | Planned |
| LAB-010 | SOC Incident Investigation | Planned |
| LAB-011 | Digital Forensics | Planned |
| LAB-012 | Mini Enterprise SOC Capstone | Planned |

## Completed Project Highlights

### LAB-001 — Virtual Lab Deployment

Completed: December 13, 2026

- Operational Ubuntu ARM64 virtual infrastructure.
- Validated networking, storage and SSH administration.
- Initial security baseline and improvement register.
- Recovery snapshot and verified local backup copy.
- 20 sanitized technical screenshots.
- 8 reconstructed technical evidence summaries.
- 28 evidence files verified using SHA-256.
- All 31 expected publication files independently
  downloaded and verified against local copies.

[View Complete Project](./lab-001-virtual-lab-deployment/README.md)

[Technical Evidence Index](./lab-001-virtual-lab-deployment/evidence-index.md)

[SHA-256 Integrity Manifest](./lab-001-virtual-lab-deployment/SHA256SUMS)


## Current Project

### LAB-002 — Linux System Administration

**Status:** In Progress

**Technical Progress:** 4 of 13 modules completed (30.8%)

![Progress](https://img.shields.io/badge/Progress-30.8%25-blue)

| Completed Module | Status |
|---|---|
| Environment Preparation | Completed |
| Linux Filesystem Hierarchy | Completed |
| Command-Line Navigation | Completed |
| File Manipulation and Searching | Completed |

### Practical Evidence

- Three technical screenshots reviewed.
- Synthetic authentication log investigation completed.
- Text-based technical evidence preserved.
- SCP evidence transfer completed.
- SHA-256 integrity verification passed.

**Next Module:** Linux Users and Groups.

Final documentation and evidence will be published after project completion.

---

## Demonstrated Technical Competencies

### Infrastructure and System Administration

- ARM64 virtualization
- UTM and QEMU deployment
- Ubuntu Server installation
- Linux command-line administration
- CPU and memory resource assessment
- Logical Volume Management (LVM)
- Filesystem and storage inspection
- systemd service management
- APT package management

### Networking

- IPv4 and IPv6 fundamentals
- TCP and UDP fundamentals
- DHCP and DNS validation
- NAT and virtual networking
- Listening port inspection
- Established connection analysis
- SSH remote administration

### Security and Cryptography

- SHA-256 integrity verification
- SSH host fingerprint verification
- ED25519 host identity
- Linux user and group analysis
- Administrative privilege assessment
- AppArmor security assessment
- Firewall configuration assessment
- Initial security findings documentation

### Security Operations

- Authentication log analysis
- System event correlation
- Service inventory
- Network exposure assessment
- Patch assessment and simulation
- Patch deployment and validation
- Initial security baseline assessment

### Recovery and Resilience

- Controlled system shutdown
- Virtual machine snapshots
- Virtual machine backups
- Recursive file comparison
- Exit code interpretation
- Backup content verification

## Security and Ethical Standards

- Use authorized and independently controlled systems.
- Isolate vulnerable training systems.
- Protect credentials and personal information.
- Apply the principle of least privilege.
- Maintain backups and recoverable configurations.
- Validate technical results before reporting completion.
- Distinguish verified results from planned activities.
- Document security testing responsibly.
- Sanitize screenshots and logs before publication.
- Never publish passwords or private cryptographic keys.
- Do not perform unauthorized testing.

---

Last updated: December 13, 2026

[Independent Project Roadmap](../01-learning-roadmap/project-roadmap.md)

[Return to Main Portfolio](../README.md)
