# Independent Cybersecurity Home Lab

## Mission

Design, implement and maintain an independent virtual
laboratory for developing practical information
technology, cybersecurity, infrastructure and
security engineering skills.

## Current Status

**Planning Stage**

Independent lab implementation has not started.

## Planned Technical Environment

| Component | Technology | Status |
| --- | --- | --- |
| Host Computer | MacBook Pro | Assessment Pending |
| Virtualization | UTM | Planned |
| Linux Server | Ubuntu Server | Planned |
| Windows Endpoint | Windows | Planned |
| Network Analysis | Wireshark | Planned |
| Network Discovery | Nmap | Planned |
| Windows Telemetry | Sysmon | Planned |
| Security Monitoring | Wazuh | Planned |
| Security Testing | Kali Linux | Future |
| Automation | Bash, Python, PowerShell | Future |

Final software selections will depend on hardware
compatibility and available system resources.

## Proposed Architecture

```mermaid
flowchart TD
    A[MacBook Pro Host] --> B[Virtualization]
    B --> C[Controlled Virtual Network]
    C --> D[Ubuntu Server]
    C --> E[Windows Endpoint]
    C --> F[Wazuh Monitoring Server]
    C --> G[Kali Linux]
    D -.-> F
    E -.-> F
```

This diagram represents the proposed future
architecture, not a currently deployed environment.

## Development Phases

### Phase 1: Infrastructure Foundations

- Host hardware assessment
- Virtualization
- Linux deployment
- Virtual networking
- System administration

### Phase 2: Endpoint Security

- Windows deployment
- User administration
- System hardening
- Security logging

### Phase 3: Security Operations

- Centralized security monitoring
- SIEM deployment
- Threat detection
- Incident investigation

### Phase 4: Advanced Development

- Authorized security testing
- Infrastructure automation
- Cloud security
- Detection engineering
- AI security

## Project Documentation

| ID | Project | Status |
| --- | --- | --- |
| LAB-001 | [Virtual Lab Deployment](./lab-001-virtual-lab-deployment/README.md) | Planned |
| LAB-002 | Linux System Administration | Planned |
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

## Security and Ethical Standards

- Use authorized and independently controlled systems.
- Isolate vulnerable training systems.
- Protect credentials and personal information.
- Maintain backups and recoverable configurations.
- Validate technical results.
- Document security testing responsibly.
- Do not perform unauthorized testing.

---

Last updated: December 12, 2026

[Independent Project Roadmap](../01-learning-roadmap/project-roadmap.md)

[Return to Main Portfolio](../README.md)
