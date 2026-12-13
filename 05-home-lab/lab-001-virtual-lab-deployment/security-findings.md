
# LAB-001: Security Findings Register

## Document Information

| Field | Details |
| --- | --- |
| Project ID | LAB-001 |
| Document | Security Findings and Remediation Register |
| Author | hethics |
| Assessment Date | December 12, 2026 |
| Documentation Date | December 13, 2026 |
| Target System | LAB-UBUNTU-01 |
| Assessment Type | Internal Security Configuration Assessment |
| Version | 1.0 |
| Status | Baseline Established — Remediation Pending |

## 1. Executive Summary

An initial security configuration assessment was
performed against an independently deployed Ubuntu
Server virtual machine.

The assessment evaluated network exposure, firewall
configuration, SSH authentication, administrative
privileges, application access controls, running
services, package maintenance and authentication logs.

Eleven configuration and maintenance findings
were documented.

One maintenance finding was resolved through
successful package upgrades.

One informational finding received operational
verification following a controlled reboot.

The remaining findings require remediation,
investigation or further assessment.

This document establishes a security baseline
for comparison against future hardening activities.

## 2. Assessment Scope

| Component | Scope |
| --- | --- |
| Target | LAB-UBUNTU-01 |
| Operating System | Ubuntu Server 24.04.5 LTS |
| Architecture | ARM64 |
| Network | UTM Shared Virtual Network |
| Assessment Method | Authenticated Local Configuration Inspection |
| Remote Administration | SSH |
| External Penetration Testing | Not Performed |
| Automated Vulnerability Scanning | Not Performed |
| Exploitation | Not Performed |

The assessment was limited to authorized laboratory
infrastructure.

This report does not represent a comprehensive
penetration test, compliance audit or formal
vulnerability assessment.

## 3. Assessment Methodology

The following methodology was used:

1. Identify the target infrastructure.
2. Validate system operation.
3. Inspect existing security configurations.
4. Inventory listening network sockets.
5. Review running system services.
6. Inspect identity and administrative privileges.
7. Evaluate effective SSH settings.
8. Review authentication logs.
9. Verify package maintenance status.
10. Record configuration findings.
11. Establish remediation recommendations.
12. Define future verification requirements.

### Security Assessment Workflow

```mermaid
flowchart TD
    A[Identify Infrastructure]
    A --> B[Collect Configuration Evidence]
    B --> C[Analyze Security Controls]
    C --> D[Identify Findings]
    D --> E[Assign Preliminary Priority]
    E --> F[Recommend Remediation]
    F --> G[Implement Approved Changes]
    G --> H[Validate Security Controls]
    H --> I[Update Findings Register]
```

LAB-001 completed the initial assessment,
findings documentation and remediation planning.

Most security configuration changes are reserved
for LAB-005: Linux Server Hardening.

## 4. Priority Classification

| Priority | Description |
| --- | --- |
| Critical | Immediate and severe security exposure |
| High | Significant security risk requiring prompt attention |
| Medium | Configuration weakness requiring planned remediation |
| Low | Limited or conditional security concern |
| Informational | Observation requiring documentation |
| Review | Additional evidence required before classification |
| Maintenance | Operational or software maintenance requirement |

Priorities are preliminary qualitative assessments
for the controlled laboratory environment.

They are not formal CVSS scores.

Actual risk depends on accessibility, authentication
requirements, existing controls and the operational
purpose of the affected system.

## 5. Finding Status Definitions

| Status | Meaning |
| --- | --- |
| Open | Finding identified; remediation pending |
| Investigate | Additional evidence required |
| Review | Configuration requires further evaluation |
| Operational Status Verified | Related functionality verified; underlying issue may remain |
| Resolved | Corrective action completed and validated |
| Accepted | Documented and approved residual risk |

---

## 6. Consolidated Findings Register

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

## 7. Findings Summary

| Classification | Count |
| --- | --- |
| Critical | 0 |
| High | 0 |
| Medium | 4 |
| Low | 4 |
| Review | 1 |
| Informational | 1 |
| Maintenance | 1 |
| Total | 11 |

The absence of high or critical findings does not
establish that the system contains no high or
critical vulnerabilities.

The assessment was limited to the inspected
configuration and collected evidence.

---

## 8. Detailed Security Findings

### F-001: Host Firewall Inactive

| Field | Details |
| --- | --- |
| Category | Network Security |
| Priority | Medium |
| Status | Open |
| Affected Asset | LAB-UBUNTU-01 |
| Planned Remediation | LAB-005 |

#### Description

The Ubuntu host firewall was inactive at the
time of the security baseline assessment.

#### Supporting Evidence

```bash
sudo ufw status verbose
sudo nft list ruleset
```

Observed UFW output:

```text
Status: inactive
```

No nftables rules were returned.

#### Potential Security Impact

Without an appropriately configured guest firewall,
network services may be reachable from systems
with network access to the virtual machine.

UTM shared networking provides a degree of
separation but is not equivalent to host-based
firewall enforcement.

Other network filtering mechanisms were not
comprehensively assessed.

#### Recommended Remediation

- Define authorized inbound network traffic.
- Establish an appropriate default-deny inbound policy.
- Permit authorized SSH administration.
- Preserve required outbound connectivity.
- Evaluate both IPv4 and IPv6 filtering.
- Enable the firewall only after preparing SSH access.
- Maintain console access for recovery.

#### Acceptance Criteria

- Firewall reports active status.
- Inbound policy matches the approved design.
- Authorized SSH remains operational.
- Unnecessary inbound connections are blocked.
- Required network and DNS functions remain operational.

#### Proposed Verification

```bash
sudo ufw status verbose
sudo nft list ruleset
sudo ss -tulnp
```

Perform authorized connectivity tests from
approved laboratory systems.

---

### F-002: SSH Listening on All Interfaces

| Field | Details |
| --- | --- |
| Category | Network Exposure |
| Priority | Medium |
| Status | Open |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
sudo ss -tulnp
```

Observed listening addresses:

```text
0.0.0.0:22
[::]:22
```

#### Potential Security Impact

SSH accepts connection attempts through its
wildcard IPv4 and IPv6 bindings, subject to
routing and other applicable network controls.

Wildcard bindings can increase exposure when
additional network interfaces or reachable
network segments are introduced.

Public internet accessibility was not verified.

#### Recommended Remediation

- Restrict SSH access to authorized management systems.
- Configure appropriate firewall rules.
- Evaluate interface-specific listening requirements.
- Account for systemd socket activation.
- Evaluate IPv6 access requirements.

Changing the SSH listening address may not
be necessary if appropriate network restrictions
are implemented.

#### Acceptance Criteria

- SSH is reachable from authorized management systems.
- Unauthorized laboratory network paths are restricted.
- Effective listening and firewall configuration are documented.
- Required administrative access remains available.

#### Proposed Verification

```bash
sudo ss -tlnp
systemctl status ssh.socket --no-pager
sudo ufw status verbose
```

---

### F-003: SSH Password Authentication Enabled

| Field | Details |
| --- | --- |
| Category | Authentication Security |
| Priority | Medium |
| Status | Open |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
sudo sshd -T | grep -E \
'^(passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

Observed configuration:

```text
passwordauthentication yes
pubkeyauthentication yes
kbdinteractiveauthentication no
```

Successful password-based SSH authentication
was also recorded in the authentication logs.

#### Potential Security Impact

Password authentication exposes the service
to password guessing and credential compromise
risks when reachable by unauthorized systems.

#### Recommended Remediation

- Generate a dedicated SSH user key pair.
- Protect the private key with appropriate permissions.
- Consider a private key passphrase.
- Install the authorized public key on the server.
- Verify successful key-based authentication.
- Disable password-based SSH authentication only
  after successful independent key-based login testing.

#### Acceptance Criteria

- Authorized SSH public key authentication succeeds.
- SSH password authentication is disabled.
- Keyboard-interactive password alternatives remain disabled.
- Existing administrative access is preserved.
- Private keys are not published or shared.

#### Proposed Verification

```bash
sudo sshd -T | grep -E \
'^(passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication) '
```

Verify authentication from a separate macOS
Terminal session before closing the original
administrative session.

---

### F-004: Potentially Unnecessary Running Services

| Field | Details |
| --- | --- |
| Category | Attack Surface Management |
| Priority | Low |
| Status | Investigate |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
systemctl list-units --type=service \
    --state=running --no-pager
```

Eighteen running services were identified.

Services selected for additional review:

| Service | Function |
| --- | --- |
| ModemManager | Mobile broadband management |
| multipathd | Device-mapper multipath management |
| udisks2 | Storage and disk management |

#### Potential Security Impact

Unnecessary services can increase operational
complexity and the amount of software that
requires maintenance and monitoring.

A running service is not automatically vulnerable
or unnecessary.

#### Recommended Remediation

- Determine the purpose of each selected service.
- Review system and package dependencies.
- Determine whether the laboratory requires it.
- Evaluate consequences before disabling services.
- Retain services required for stable operation.

#### Acceptance Criteria

- Each selected service has a documented purpose.
- Dependencies have been evaluated.
- Unnecessary services are disabled only when justified.
- Required storage and networking remain functional.
- No unexpected failed units are introduced.

#### Proposed Verification

```bash
systemctl status ModemManager.service --no-pager
systemctl status multipathd.service --no-pager
systemctl status udisks2.service --no-pager
systemctl --failed --no-pager
```

---

### F-005: AppArmor Package Installation Warning

| Field | Details |
| --- | --- |
| Category | Application Access Control |
| Priority | Informational |
| Status | Operational Status Verified |

#### Supporting Evidence

During package maintenance, the following
warning appeared:

```text
/var/lib/dpkg/info/apparmor.postinst: 148:
[: Illegal number: yes
```

#### Investigation Performed

- Reviewed package upgrade output.
- Performed a controlled reboot.
- Inspected package database consistency.
- Checked package dependencies.
- Inspected failed system units.
- Verified AppArmor module and profile status.

```bash
sudo dpkg --audit
sudo apt-get check
systemctl --failed --no-pager
sudo aa-status
```

#### Observed Results

| Metric | Result |
| --- | --- |
| AppArmor Module | Loaded |
| Loaded Profiles | 117 |
| Enforce Mode Profiles | 23 |
| Complain Mode Profiles | 4 |
| Unconfined Mode Profiles | 90 |
| Failed System Units | 0 |
| Package Dependency Problems | None Reported |

The rsyslog process was observed operating
under an enforced AppArmor profile.

#### Assessment

AppArmor was operational following the reboot.

The original warning's underlying cause
was not conclusively established.

Loaded profile counts alone do not prove
comprehensive application confinement.

#### Recommended Follow-Up

- Investigate the package script warning if it recurs.
- Review AppArmor service and kernel messages.
- Evaluate profile enforcement during LAB-005.
- Confirm that required application policies operate correctly.

#### Acceptance Criteria

- AppArmor remains operational.
- Required security profiles load successfully.
- Relevant application confinement is validated.
- Any recurring package installation warning is investigated.

---

### F-006: Outstanding Package Updates

| Field | Details |
| --- | --- |
| Category | Patch Management |
| Priority | Maintenance |
| Status | Resolved |
| Resolution Date | December 12, 2026 |

#### Supporting Evidence

The initial package assessment identified
45 available package upgrades.

```bash
sudo apt update
apt list --upgradable
```

#### Potential Security Impact

Outdated software may contain known vulnerabilities,
functional defects or reliability problems.

The available upgrades were not individually
classified as security patches.

#### Remediation Performed

```bash
sudo apt upgrade --simulate
sudo apt upgrade
```

Proposed changes were reviewed before installation.

#### Verification Performed

```bash
sudo apt update
apt list --upgradable
sudo dpkg --audit
sudo apt-get check
```

A controlled reboot was also performed.

#### Verified Results

| Metric | Result |
| --- | --- |
| Initial Available Updates | 45 |
| Packages Upgraded | 45 |
| New Packages | 0 |
| Removed Packages | 0 |
| Remaining Updates | 0 |
| Package Database Problems | None Reported |
| Dependency Problems | None Reported |
| Post-Reboot SSH | Successful |
| Failed System Units | 0 |

#### Resolution

The identified maintenance requirement was
successfully addressed.

Package update status represents the recorded
assessment date and will change over time.

#### Ongoing Recommendation

- Maintain routine package inventory.
- Review available security advisories.
- Verify automatic upgrade operation.
- Validate system health after maintenance.

---

### F-007: Root SSH Non-Password Authentication Permitted

| Field | Details |
| --- | --- |
| Category | Privileged Access Management |
| Priority | Medium |
| Status | Open |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
sudo sshd -T | grep '^permitrootlogin '
```

Observed result:

```text
permitrootlogin without-password
```

#### Potential Security Impact

The observed setting prohibits password and
keyboard-interactive root authentication but
permits supported non-password methods.

If appropriate root credentials or authorized
keys exist, direct privileged remote access
may be possible.

Successful direct root login was not tested.

#### Recommended Remediation

Prohibit direct root SSH authentication.

Use an individually identifiable administrative
account with controlled sudo access.

#### Proposed Target Configuration

```text
PermitRootLogin no
```

#### Acceptance Criteria

- Effective SSH configuration prohibits root login.
- Normal administrative SSH access remains functional.
- Authorized sudo operations remain functional.
- Configuration syntax is validated before activation.

#### Proposed Verification

```bash
sudo sshd -t
sudo sshd -T | grep '^permitrootlogin '
sudo whoami
```

---

### F-008: SSH X11 Forwarding Enabled

| Field | Details |
| --- | --- |
| Category | Remote Access Security |
| Priority | Low |
| Status | Open |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
sudo sshd -T | grep '^x11forwarding '
```

Observed result:

```text
x11forwarding yes
```

#### Potential Security Impact

X11 forwarding permits certain graphical
application connections through SSH when
supporting requirements are satisfied.

This capability is not required for the
current command-line server workload.

#### Recommended Remediation

Disable X11 forwarding unless a documented
operational requirement exists.

#### Proposed Target Configuration

```text
X11Forwarding no
```

#### Acceptance Criteria

- Effective configuration disables X11 forwarding.
- Standard SSH remote shell access remains operational.
- No required graphical workflow is disrupted.

---

### F-009: SSH TCP Forwarding Enabled

| Field | Details |
| --- | --- |
| Category | Network Access Control |
| Priority | Low |
| Status | Open |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
sudo sshd -T | grep '^allowtcpforwarding '
```

Observed result:

```text
allowtcpforwarding yes
```

#### Potential Security Impact

SSH TCP forwarding can permit authorized users
to establish tunneled network connections.

Unnecessary forwarding capabilities may
complicate network access control.

Disabling built-in SSH forwarding does not
prevent every possible tunneling mechanism
available to users with shell access.

#### Recommended Remediation

Evaluate legitimate forwarding requirements.

Disable built-in SSH TCP forwarding if it is
not needed for the laboratory workload.

#### Proposed Target Configuration

```text
AllowTcpForwarding no
```

#### Acceptance Criteria

- Forwarding requirements are documented.
- Effective configuration matches the approved policy.
- Normal SSH administration remains operational.

---

### F-010: Potential Elevated Privileges Through LXD Group

| Field | Details |
| --- | --- |
| Category | Identity and Privilege Management |
| Priority | Review |
| Status | Investigate |
| Planned Remediation | LAB-002 / LAB-005 |

#### Supporting Evidence

```bash
id
getent group sudo
```

The administrative user belongs to the
following groups:

```text
labadmin
adm
cdrom
sudo
dip
plugdev
lxd
```

#### Potential Security Impact

Membership in the LXD administrative group
can provide extensive privileges when a
corresponding LXD service is installed and
accessible.

Group membership alone does not establish
that LXD is installed or operational.

The existing administrative account also
has sudo privileges.

#### Recommended Investigation

- Verify whether LXD is installed.
- Determine whether an LXD service is operational.
- Review group membership requirements.
- Assess access to container management interfaces.
- Remove unnecessary privileges only after
  evaluating operational dependencies.

#### Proposed Investigation Commands

```bash
getent group lxd
id labadmin
command -v lxd
snap list
```

These investigation commands are proposed
for future assessment.

#### Acceptance Criteria

- LXD installation and service status are documented.
- Administrative group membership is justified.
- Unnecessary access is removed when appropriate.
- Required administrative functionality is preserved.

---

### F-011: SSH Maximum Authentication Attempts

| Field | Details |
| --- | --- |
| Category | Authentication Security |
| Priority | Low |
| Status | Review |
| Planned Remediation | LAB-005 |

#### Supporting Evidence

```bash
sudo sshd -T | grep '^maxauthtries '
```

Observed result:

```text
maxauthtries 6
```

#### Potential Security Impact

The setting controls the maximum number
of authentication attempts permitted per
SSH connection.

A restrictive configuration can reduce
some repeated authentication attempts
within a single connection.

It does not independently prevent repeated
new connections or distributed password
guessing activity.

#### Recommended Remediation

Evaluate reducing the maximum authentication
attempts to three.

Consider compatibility with SSH agents,
multiple identities and legitimate
administrative workflows.

#### Proposed Target Configuration

```text
MaxAuthTries 3
```

#### Acceptance Criteria

- Authentication limits match the approved policy.
- Authorized key-based authentication succeeds.
- Legitimate administration remains functional.
- Authentication behavior is documented.

---

## 9. Additional Security Observations

The following observations are recorded separately
from the original eleven findings.

| Observation | Status |
| --- | --- |
| Guest Disk Encryption | Not Enabled |
| External Backup | Not Implemented |
| Full Recovery Testing | Not Performed |
| Checksum Manifest Signature Authentication | Not Performed |
| Scheduled Unattended Upgrade Execution | Not Tested |
| External Network Exposure Testing | Not Performed |
| macOS Terminal Application Data Permission | Review Required |

These observations represent additional
security, governance and resilience considerations.

They have not been assigned formal finding
identifiers or independently evaluated for severity.

## 10. Existing Positive Security Controls

| Control | Observed Result |
| --- | --- |
| Installation Media Integrity | SHA-256 Comparison Passed |
| SSH Host Identity | Fingerprint Verified |
| Administrative Privileges | Identified and Verified |
| Empty SSH Passwords | Prohibited |
| Keyboard-Interactive Authentication | Disabled |
| Application Access Control | AppArmor Operational |
| System Logging | Operational |
| Authentication Logs | Reviewed |
| Time Synchronization | NTP Synchronized |
| Automatic Package Updates | Configured |
| Package Maintenance | Completed |
| Recovery Snapshot | Created |
| Local Backup | Created |
| Backup Content Verification | Passed |

These controls establish a functional starting
point for subsequent security improvements.

## 11. Remediation Roadmap

### Phase A: Preparation

- Confirm host authorization.
- Review the existing recovery baseline.
- Confirm direct console access.
- Record current security settings.
- Verify current package maintenance status.

### Phase B: Authentication and Privileges

- Implement SSH key-based authentication.
- Verify access in a separate session.
- Disable SSH password authentication.
- Prohibit direct root SSH authentication.
- Review administrative groups.
- Evaluate authentication attempt limits.

### Phase C: Network Security

- Define authorized management traffic.
- Configure appropriate firewall rules.
- Enable firewall enforcement.
- Verify authorized connectivity.
- Evaluate SSH listening and forwarding policies.

### Phase D: Attack Surface Reduction

- Review unnecessary services.
- Evaluate service dependencies.
- Disable unnecessary functionality when justified.
- Review AppArmor policy effectiveness.

### Phase E: Post-Hardening Validation

- Repeat the initial security assessment.
- Compare baseline and hardened configurations.
- Verify SSH and administrative access.
- Verify network functionality.
- Inspect failed system services.
- Review authentication logs.
- Document remediation results.

### Phase F: Recovery and Documentation

- Create a new post-hardening recovery point.
- Verify backup contents.
- Perform controlled restoration testing.
- Review outstanding risks.
- Update the findings register.

## 12. Change Management and Lockout Prevention

Security configuration changes must be implemented
incrementally.

Before modifying SSH or firewall settings:

1. Preserve a recovery point.
2. Confirm direct access through the VM console.
3. Maintain an existing authenticated session.
4. Review the proposed configuration.
5. Validate SSH configuration syntax.
6. Apply one controlled change at a time.
7. Test access through a separate session.
8. Confirm expected system behavior.
9. Record the result.
10. Roll back safely if validation fails.

No proposed hardening configuration in this
document should be interpreted as already deployed.

## 13. Remediation Tracking

| Finding | Remediation Target | Verification | Closure Status |
| --- | --- | --- | --- |
| F-001 | LAB-005 | Firewall and connectivity tests | Pending |
| F-002 | LAB-005 | Authorized network access review | Pending |
| F-003 | LAB-005 | SSH authentication testing | Pending |
| F-004 | LAB-005 | Service and dependency review | Pending |
| F-005 | LAB-005 | AppArmor policy review | Operational Status Verified |
| F-006 | LAB-001 | APT and system health validation | Resolved |
| F-007 | LAB-005 | Effective SSH configuration | Pending |
| F-008 | LAB-005 | X11 forwarding configuration | Pending |
| F-009 | LAB-005 | TCP forwarding configuration | Pending |
| F-010 | LAB-002 / LAB-005 | Group and service assessment | Pending |
| F-011 | LAB-005 | Authentication policy testing | Pending |

Findings will not be marked resolved until
appropriate corrective actions and verification
have been completed.

## 14. Assessment Limitations

- Single virtual machine assessed.
- Limited to collected configuration evidence.
- No automated vulnerability scanner used.
- No external exposure testing performed.
- No exploitation testing performed.
- No comprehensive compliance assessment performed.
- No formal CVSS scoring performed.
- Limited authentication log review.
- No full backup restoration test performed.
- Most remediation activities remain pending.

The findings register should be treated as
an initial configuration baseline rather
than a comprehensive security certification.

## 15. Conclusion

The initial security assessment established
a documented understanding of the Ubuntu
server's security posture.

Eleven findings were recorded with supporting
evidence, preliminary priorities, recommended
remediation and verification requirements.

The package maintenance finding was resolved.

AppArmor operational status was verified
following a package installation warning.

Remaining configuration findings will be
addressed through subsequent laboratory exercises,
particularly LAB-005: Linux Server Hardening.

The assessment demonstrates foundational skills
in security configuration review, network exposure
analysis, identity and access assessment, patch
management, risk documentation and remediation planning.

## Related Documentation

- [LAB-001 Technical Report](./README.md)
- [Laboratory Architecture](./architecture.md)
- [Implementation Log](./implementation-log.md)
- [Command Reference](./command-reference.md)
- [Home Lab Overview](../README.md)
- [Independent Project Roadmap](../../01-learning-roadmap/project-roadmap.md)

## Technical References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [OpenSSH Server Configuration Manual](https://man.openbsd.org/sshd_config)
- [AppArmor Documentation](https://apparmor.net/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [LXD Documentation](https://documentation.ubuntu.com/lxd/)

---

Author: hethics

Assessment baseline: December 12, 2026

Document version: 1.0

Last updated: December 13, 2026
