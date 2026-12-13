
# LAB-001: Laboratory Architecture

## Document Information

| Field | Details |
| --- | --- |
| Project | LAB-001 |
| Document | Infrastructure Architecture |
| Author | hethics |
| Version | 1.0 |
| Baseline Date | December 12, 2026 |
| Documentation Date | December 13, 2026 |
| Status | As-Built Architecture |

## 1. Architecture Overview

The independent cybersecurity laboratory is designed
as a controlled virtual environment for practical
Linux administration, networking, defensive security,
cryptography and security operations training.

The initial deployment consists of an Apple Silicon
physical host running an ARM64 Ubuntu Server
virtual machine through UTM and QEMU.

This document describes the architecture as implemented
and validated during LAB-001 rather than a proposed
future environment.

## 2. Design Objectives

- Maintain a lightweight virtual infrastructure.
- Minimize resource consumption on the physical host.
- Support native ARM64 guest virtualization.
- Establish reliable remote administration.
- Maintain controlled virtual networking.
- Support repeatable cybersecurity exercises.
- Preserve recoverable system configurations.
- Enable incremental infrastructure expansion.
- Separate implemented controls from planned improvements.

## 3. Physical Host Architecture

| Component | Specification |
| --- | --- |
| Host | MacBook Pro 13-inch, 2022 |
| Processor | Apple M2 |
| Architecture | ARM64 |
| CPU Cores | 8 |
| Unified Memory | 8 GB |
| Operating System | macOS Tahoe 26.5.1 |
| Virtualization Platform | UTM |
| Virtualization Engine | QEMU 10.0 ARM |
| Hardware Acceleration | Enabled |

### Resource Planning

The physical host provides sufficient resources
for the initial lightweight Linux server.

Available memory and storage will be reassessed
before deploying additional virtual machines,
Windows endpoints or centralized security
monitoring platforms.

Concurrent deployment of all proposed future
systems has not been validated.

## 4. Logical Infrastructure Architecture

```mermaid
flowchart TD
    EXT[External Network]

    subgraph HOST["Physical Host: MacBook Pro M2"]
        MAC[macOS]
        TERM[macOS Terminal]
        UTM[UTM / QEMU ARM64]

        MAC --> TERM
        MAC --> UTM

        NET[Shared Virtual Network / NAT]
        UTM --> NET

        subgraph VM["LAB-UBUNTU-01"]
            OS[Ubuntu Server 24.04.5 LTS]
            SSH[OpenSSH Server]
            LVM[Logical Volume Management]
            AA[AppArmor]
            LOG[System and Authentication Logs]
            APT[APT Package Management]
            FW[UFW - Inactive at Baseline]

            OS --- SSH
            OS --- LVM
            OS --- AA
            OS --- LOG
            OS --- APT
            OS --- FW
        end

        NET --- VM
        TERM -->|SSH TCP 22| SSH

        SNAP[Baseline Disk Snapshot]
        BACKUP[Separate Local VM Backup]

        VM -.-> SNAP
        VM -.-> BACKUP
    end

    EXT <--> MAC
```

The architecture establishes a functional foundation
for additional independent cybersecurity projects.

## 5. Virtual Machine Inventory

| Component | Configuration |
| --- | --- |
| Virtual Machine | LAB-UBUNTU-01 |
| Hostname | lab-ubuntu-01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Distribution | Noble Numbat |
| Architecture | aarch64 |
| Kernel at Baseline | 6.8.0-155-generic |
| Virtual CPUs | 2 |
| Allocated Memory | 2048 MiB |
| Virtual Disk | 30 GiB |
| Network Adapter | VirtIO |
| Network Mode | Shared Network |
| Storage | Guided LVM |
| Swap | 2 GiB |
| Shared Directory | Disabled |
| Remote Administration | OpenSSH |

## 6. Network Architecture

### 6.1 Network Topology

```mermaid
flowchart LR
    EXT[External Network]

    subgraph HOST["macOS Host"]
        NAT["UTM Shared Network / NAT"]
        CLIENT["SSH Client<br/>192.168.64.1"]
    end

    subgraph GUEST["Ubuntu Guest"]
        NIC["enp0s1<br/>192.168.64.2/24"]
        SSH["OpenSSH<br/>TCP 22"]
        DNS["Local DNS Resolver<br/>TCP/UDP 53"]

        NIC --- SSH
        NIC --- DNS
    end

    EXT <--> NAT
    NAT <--> NIC
    CLIENT -->|Encrypted SSH Session| SSH
```

The diagram is a logical representation of the
observed network configuration.

External inbound accessibility was not independently
tested.

### 6.2 Observed Addressing

| Component | Address |
| --- | --- |
| Virtual Subnet | 192.168.64.0/24 |
| Host-Side Virtual Network Address | 192.168.64.1 |
| Guest IPv4 Address | 192.168.64.2 |
| Default Gateway | 192.168.64.1 |
| Observed Upstream DNS | 192.168.64.1 |
| Guest Interface | enp0s1 |
| Address Assignment | DHCP |
| IPv6 | Configured |

Addresses were observed during LAB-001 and may
change through DHCP.

The listed IPv4 addresses belong to a private
virtual network.

### 6.3 Network Validation

| Test | Result |
| --- | --- |
| Interface Status | Operational |
| IPv4 Assignment | Verified |
| Default Routing | Verified |
| Gateway Reachability | Passed |
| External IP Reachability | Passed |
| DNS Resolution | Passed |
| HTTPS Connectivity | Passed |
| Host-to-Guest SSH | Passed |
| Packet Loss During Ping Tests | 0% |

### 6.4 Network Services

| Port | Protocol | Function | Binding |
| --- | --- | --- | --- |
| 22 | TCP | SSH | All IPv4 interfaces |
| 22 | TCP/IPv6 | SSH | All IPv6 interfaces |
| 53 | TCP/UDP | DNS Resolver | Loopback |
| 68 | UDP | DHCPv4 Client | Virtual Interface |
| 546 | UDP | DHCPv6 Client | IPv6 Link-Local |

No unexpected application listeners were identified
in the collected socket inventory.

## 7. Storage Architecture

The virtual disk uses a guided Logical Volume
Management configuration.

```mermaid
flowchart TD
    DISK["Virtual Disk: 30 GiB"]

    DISK --> EFI["EFI Partition: 1 GiB"]
    DISK --> BOOT["Boot Partition: 2 GiB"]
    DISK --> PV["LVM Physical Volume: 26.9 GiB"]

    PV --> VG["ubuntu-vg"]

    VG --> LV["ubuntu-lv: 13.47 GiB"]
    VG --> FREE["Free VG Capacity: 13.47 GiB"]

    LV --> ROOT["Root Filesystem"]
```

| Storage Component | Approximate Capacity |
| --- | --- |
| Virtual Disk | 30 GiB |
| EFI Partition | 1 GiB |
| Boot Partition | 2 GiB |
| LVM Physical Volume | 26.9 GiB |
| Root Logical Volume | 13.47 GiB |
| Free Volume Group Capacity | 13.47 GiB |
| Swap | 2 GiB |

Capacity values are rounded.

The unused volume group capacity is available
for future storage administration exercises.

Disk encryption was not enabled during initial
deployment.

Sensitive production data must not be stored
in this training environment without additional
appropriate safeguards.

## 8. Security Architecture

### 8.1 Observed Security Controls

| Control | Baseline Status |
| --- | --- |
| SSH Host Identity Verification | Verified |
| SSH Password Authentication | Enabled |
| SSH Public Key Authentication | Enabled but Not Tested |
| Direct Root SSH | Non-Password Methods Permitted |
| Empty SSH Passwords | Prohibited |
| Administrative Access | sudo |
| AppArmor | Operational |
| Host Firewall | Inactive |
| nftables Rules | None Returned |
| Automatic Updates | Configured |
| System Logging | Operational |
| NTP Time Synchronization | Active and Synchronized |
| Shared Host Directory | Disabled |
| Disk Encryption | Not Enabled |

### 8.2 Security Boundaries

```mermaid
flowchart TD
    A[External Network]
    B[Physical macOS Host]
    C[UTM Shared Virtual Network]
    D[Guest Network Interface]
    E[Guest Firewall - Inactive]
    F[Ubuntu Operating System]
    G[SSH Authentication]
    H[Linux User and Group Permissions]
    I[AppArmor Profiles]

    A <--> B
    B <--> C
    C <--> D
    D <--> E
    E <--> F

    F --> G
    F --> H
    F --> I
```

The shared virtual network provides a degree of
network separation but is not equivalent to
complete network isolation.

Guest firewall enforcement was not enabled at
the conclusion of LAB-001.

The initial security architecture will be improved
during LAB-005: Linux Server Hardening.

## 9. Remote Administration Architecture

SSH provides remote command-line administration
from the macOS host to the Ubuntu guest.

```mermaid
sequenceDiagram
    participant M as macOS SSH Client
    participant U as Ubuntu SSH Server

    M->>U: TCP connection to port 22
    M<<->>U: SSH protocol negotiation
    U->>M: Server host key
    Note over M: Verify server fingerprint
    M<<->>U: Cryptographic key exchange
    M<<->>U: Encrypted user authentication
    U->>M: Authorized remote shell
    M<<->>U: Encrypted administration session
```

This sequence is conceptual rather than a packet-level
capture of the complete SSH handshake.

### Authentication Design

- ED25519 server fingerprint independently compared.
- Password-based user authentication verified.
- Remote shell access verified.
- Post-reboot SSH connectivity verified.
- Public key authentication deployment reserved
  for future hardening.

## 10. Logging and Monitoring Architecture

```mermaid
flowchart LR
    SSH[SSH Authentication]
    SYS[System Services]
    KERNEL[Kernel Events]

    JOURNAL[systemd-journald]
    SYSLOG[rsyslog]
    ADMIN[Local Administrative Review]

    SSH --> JOURNAL
    SYS --> JOURNAL
    KERNEL --> JOURNAL

    JOURNAL --> SYSLOG
    JOURNAL --> ADMIN
    SYSLOG --> ADMIN
```

This diagram represents the logical local logging
architecture.

Exact log forwarding and storage paths were not
independently traced during LAB-001.

The following capabilities were validated:

- SSH service log retrieval.
- Successful authentication event identification.
- Login history inspection.
- System reboot correlation.
- Service restart correlation.
- UTC time synchronization.

Centralized log collection and SIEM integration
have not yet been deployed.

## 11. Recovery Architecture

```mermaid
flowchart TD
    BASE["Validated Ubuntu Server"]

    BASE --> SHUTDOWN["Controlled Shutdown"]
    SHUTDOWN --> VM["Powered-Off VM Package"]

    VM --> SNAP["Baseline Disk Snapshot"]
    VM --> COPY["Separate Local VM Backup"]

    COPY --> VERIFY["Recursive Content Comparison"]
    VERIFY --> RESULT["Exit Code 0"]

    SNAP -.-> RESTORE["Future Restoration Testing"]
    RESULT -.-> RESTORE
```

### Recovery Inventory

| Component | Status |
| --- | --- |
| Powered-Off Disk Snapshot | Created |
| Local VM Package Backup | Created |
| Backup Package Size | 5.62 GB |
| Backup Content Verification | Passed |
| Verification Exit Code | 0 |
| External Backup | Planned |
| Snapshot Restoration Test | Not Performed |
| Full Backup Recovery Test | Not Performed |

The original virtual machine and local backup are
stored separately on the same physical host.

This provides recovery options for certain
configuration problems and accidental changes,
but does not protect against complete physical
storage failure.

## 12. Architecture Decisions

| Decision | Rationale |
| --- | --- |
| ARM64 Ubuntu Server | Compatible with Apple Silicon |
| UTM with QEMU | Supported virtual machine deployment |
| Server Instead of Desktop OS | Lower resource requirements |
| 2 GiB Guest Memory | Preserve host resources |
| 2 Virtual CPUs | Suitable for initial Linux workloads |
| 30 GiB Virtual Disk | Capacity for foundational exercises |
| LVM Storage | Support future storage expansion exercises |
| Shared Networking | Enable guest connectivity and administration |
| SSH Administration | Efficient command-line remote access |
| UTC Time Zone | Consistent security event correlation |
| Powered-Off Snapshot | Preserve initial disk state |
| Verified Local Backup | Additional recovery safeguard |

## 13. Architecture Constraints

- Host memory limited to 8 GB.
- ARM64 guest and software compatibility.
- Shared physical storage capacity.
- No independent external backup at baseline.
- No completed backup restoration testing.
- Guest firewall enforcement not yet configured.
- SSH password authentication remains enabled.
- No centralized security monitoring.
- No Windows endpoint deployment.
- Public internet exposure not independently tested.

These limitations are documented to support
responsible future architecture development.

## 14. Future Architecture

```mermaid
flowchart TD
    HOST[Virtualization Infrastructure]
    NET[Controlled Virtual Networks]

    HOST --> NET

    NET --> LINUX[Linux Server]
    NET --> WIN[Windows Endpoint]
    NET --> SIEM[Centralized Security Monitoring]
    NET --> TEST[Authorized Security Testing VM]

    LINUX -.->|Security Telemetry| SIEM
    WIN -.->|Endpoint Telemetry| SIEM

    SIEM --> SOC[Security Operations and Investigation]
```

The future architecture is a proposed design.

Additional virtual machines and monitoring
platforms have not yet been deployed.

Implementation depends on hardware resources,
ARM64 compatibility, network isolation and
future laboratory requirements.

## 15. Related Documentation

- [LAB-001 Technical Report](./README.md)
- [Home Lab Overview](../README.md)
- [Independent Project Roadmap](../../01-learning-roadmap/project-roadmap.md)

## References

- [UTM Documentation](https://docs.getutm.app/)
- [QEMU Documentation](https://www.qemu.org/docs/master/)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [OpenSSH](https://www.openssh.com/)

---

Author: hethics

Architecture baseline: December 12, 2026

Document version: 1.0
