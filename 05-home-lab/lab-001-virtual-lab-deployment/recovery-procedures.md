
# LAB-001: Backup, Recovery and Operational Runbook

## Document Information

| Field | Details |
| --- | --- |
| Project ID | LAB-001 |
| Document | Backup and Recovery Runbook |
| Author | hethics |
| Target System | LAB-UBUNTU-01 |
| Baseline Date | December 12, 2026 |
| Documentation Date | December 13, 2026 |
| Version | 1.0 |
| Status | Recovery Artifacts Created — Restoration Testing Pending |

## 1. Purpose

This runbook establishes standardized procedures
for preserving, verifying and recovering the
independent cybersecurity laboratory environment.

Its objectives are to:

- Protect the initial laboratory configuration.
- Reduce the impact of configuration errors.
- Support safe security experimentation.
- Establish repeatable maintenance procedures.
- Preserve recoverable virtual machine states.
- Verify backup content integrity.
- Support future disaster recovery exercises.
- Document recovery limitations.

The runbook distinguishes procedures already
performed from proposed recovery operations
that have not yet been tested.

## 2. Infrastructure Inventory

| Component | Configuration |
| --- | --- |
| Physical Host | MacBook Pro M2 |
| Host Architecture | ARM64 |
| Host Memory | 8 GB |
| Virtualization Platform | UTM |
| Virtualization Engine | QEMU 10.0 ARM |
| Virtual Machine | LAB-UBUNTU-01 |
| Guest OS | Ubuntu Server 24.04.5 LTS |
| Virtual CPUs | 2 |
| Guest Memory | 2 GiB |
| Virtual Disk | 30 GiB |
| Storage Configuration | LVM |
| Remote Administration | SSH |
| Network Mode | Shared Network |

## 3. Recovery Terminology

| Term | Definition |
| --- | --- |
| Backup | Separate copy of data or system resources |
| Snapshot | Saved point-in-time virtual machine state |
| Restore | Recover data or system state from a recovery artifact |
| Rollback | Return a system to a previously saved state |
| Clone | Separate virtual machine created from an existing VM |
| Baseline | Documented reference configuration |
| Integrity | Confidence that compared data has not changed unexpectedly |
| Resilience | Ability to withstand and recover from disruptions |
| Disaster Recovery | Restoration of systems following significant disruption |
| RPO | Maximum acceptable data loss measured in time |
| RTO | Target time within which service should be restored |

Snapshots and backups serve different purposes.

A snapshot is useful for configuration rollback,
while a separate backup provides an additional
recovery option.

Neither guarantees successful recovery without
appropriate restoration testing.

## 4. Recovery Inventory

| Recovery Artifact | Status |
| --- | --- |
| Original Virtual Machine | Operational at Last Validation |
| Powered-Off Disk Snapshot | Created |
| Separate Local VM Backup | Created |
| Backup Content Comparison | Passed |
| Snapshot Restoration | Not Tested |
| Full Backup Restoration | Not Tested |
| External Backup | Planned |
| Recovery Time Measurement | Not Performed |
| Recovery Point Measurement | Not Performed |

### Original Virtual Machine

```text
LAB-UBUNTU-01.utm
```

### Baseline Snapshot

```text
BASELINE-01-POST-INSTALL-2026-12-12
```

### Local Backup

```text
LAB-UBUNTU-01-BASELINE-2026-12-12.utm
```

Backup location:

```text
~/Cybersecurity-Lab/Backups/
```

The backup package was approximately 5.62 GB
according to Finder.

The allocated storage reported by du was
approximately 5.2 GiB.

## 5. Recovery Architecture

```mermaid
flowchart TD
    A[Original Virtual Machine]
    A --> B[Controlled Shutdown]
    B --> C[Baseline Disk Snapshot]
    B --> D[Separate Local VM Backup]

    D --> E[Recursive Content Comparison]
    E --> F[Verification Exit Code 0]

    C -.-> G[Future Snapshot Restoration Test]
    F -.-> H[Future Full Backup Restoration Test]
    D -.-> I[Planned External Backup]
```

The original virtual machine, snapshot and
local backup currently reside on the same
physical host.

This architecture supports recovery from
certain configuration and operational errors.

It does not provide complete protection
against physical storage failure, theft,
device loss or destructive host compromise.

---

## 6. RUN-001: Controlled Virtual Machine Startup

### Purpose

Start the laboratory environment and verify
basic system availability.

### Execution Environment

- UTM management interface
- Native macOS Terminal
- Ubuntu console or SSH session

### Procedure

1. Open UTM.
2. Select LAB-UBUNTU-01.
3. Confirm the intended virtual machine.
4. Start the virtual machine.
5. Allow Ubuntu to complete startup.
6. Verify the guest network address.
7. Establish authorized SSH access.

From the Ubuntu console:

```bash
ip -br addr
```

From macOS Terminal:

```bash
ssh labadmin@192.168.64.2
```

The guest IP address may change through DHCP.

### Startup Validation

Inside the Ubuntu session:

```bash
whoami
hostname
uptime
uname -r
systemctl --failed --no-pager
```

### Acceptance Criteria

- Virtual machine starts successfully.
- Expected operating system is available.
- Authorized authentication succeeds.
- Expected hostname is confirmed.
- No unexpected failed system units appear.

### Validation Status

Successful startup and SSH reconnection were
verified during LAB-001.

---

## 7. RUN-002: Controlled Virtual Machine Shutdown

### Purpose

Gracefully stop Ubuntu before backup creation
or maintenance requiring a powered-off VM.

### Procedure

Confirm the execution environment:

```bash
whoami
hostname
uname -s
```

Expected environment:

```text
labadmin
lab-ubuntu-01
Linux
```

Shut down the Ubuntu guest:

```bash
sudo shutdown -h now
```

The SSH connection will disconnect.

Return to UTM and confirm that the virtual
machine is no longer running.

### Acceptance Criteria

- Guest shutdown completes.
- Active remote sessions terminate.
- UTM reports that the VM is not running.

### Validation Status

Successfully performed during LAB-001.

---

## 8. RUN-003: Baseline Snapshot Creation

### Purpose

Preserve a known virtual disk state before
major configuration or security changes.

### Prerequisites

- Virtual machine operating normally.
- Required validation completed.
- Sufficient host storage available.
- Guest gracefully powered off.

### Procedure

1. Open the UTM management interface.
2. Select the intended virtual machine.
3. Confirm the VM is not running.
4. Open the Snapshots section.
5. Create a new snapshot.
6. Assign a descriptive name.
7. Verify that the snapshot appears.
8. Record its creation date and type.

### Naming Convention

```text
BASELINE-[NUMBER]-[PURPOSE]-[YYYY-MM-DD]
```

Example:

```text
BASELINE-01-POST-INSTALL-2026-12-12
```

### Observed LAB-001 Results

| Component | Result |
| --- | --- |
| Snapshot Type | Disks Only |
| VM State | Powered Off |
| Creation Date | December 12, 2026 |
| Snapshot Present | Yes |
| Restore Option Available | Yes |

### Acceptance Criteria

- Snapshot exists in the UTM interface.
- Snapshot has a meaningful identifier.
- Creation date and purpose are documented.
- The original virtual machine remains available.

Snapshot creation does not establish successful
restoration.

### Validation Status

Snapshot creation completed.

Restoration testing remains outstanding.

---

## 9. RUN-004: Local Virtual Machine Backup

### Purpose

Create a separate copy of the complete
virtual machine package.

### Prerequisites

- Guest gracefully powered off.
- UTM closed before copying.
- Sufficient destination storage.
- Authorized access to the VM files.

### Verify Available Storage

From macOS Terminal:

```bash
df -h "$HOME"
```

### Verify Backup Directory

```bash
ls -ld ~/Cybersecurity-Lab/Backups
```

If the directory does not exist:

```bash
mkdir -p ~/Cybersecurity-Lab/Backups
```

### Backup Procedure

1. Select the virtual machine in UTM.
2. Use Show in Finder to locate its package.
3. Confirm the correct source package.
4. Quit UTM.
5. Copy the complete .utm package.
6. Paste the copy into the Backups directory.
7. Rename only the backup copy.
8. Verify the original package still exists.
9. Compare reported package sizes.
10. Perform content verification.

### Backup Naming Convention

```text
[VM-NAME]-[PURPOSE]-[YYYY-MM-DD].utm
```

### Observed Backup Filename

```text
LAB-UBUNTU-01-BASELINE-2026-12-12.utm
```

### Inspect Backup

```bash
ls -lh ~/Cybersecurity-Lab/Backups/
du -sh ~/Cybersecurity-Lab/Backups/*.utm
```

### Acceptance Criteria

- Original VM package remains intact.
- Backup package exists separately.
- Backup filename is correct.
- Reported package sizes are consistent.
- Recursive content comparison completes successfully.

### Validation Status

Successfully performed during LAB-001.

---

## 10. RUN-005: Backup Content Verification

### Purpose

Compare the contents of the original virtual
machine package against its local backup.

### Execution Environment

Native macOS Terminal.

### Prerequisites

- Virtual machine powered off.
- UTM closed.
- Original and backup packages correspond
  to the same recovery point.
- Required file access permissions available.

### Define Package Locations

```bash
SOURCE_VM="$HOME/Library/Containers/com.utmapp.UTM/Data/Documents/LAB-UBUNTU-01.utm"

BACKUP_VM="$HOME/Cybersecurity-Lab/Backups/LAB-UBUNTU-01-BASELINE-2026-12-12.utm"
```

Confirm the paths before executing the comparison.

### Verify Directory Existence

```bash
ls -ld "$SOURCE_VM"
ls -ld "$BACKUP_VM"
```

### Recursive Comparison

```bash
diff -qr "$SOURCE_VM" "$BACKUP_VM"
echo "Verification exit code: $?"
```

### Exit Code Interpretation

| Exit Code | Meaning |
| --- | --- |
| 0 | No differences detected |
| 1 | Differences detected |
| Greater than 1 | Comparison error |

### Observed LAB-001 Result

```text
Verification exit code: 0
```

### Outcome

No differences were detected in the compared
directory entries and file contents.

### Important Limitations

This comparison does not independently verify:

- Successful virtual machine startup.
- Successful backup restoration.
- Complete filesystem metadata equivalence.
- Protection against physical disk failure.
- Protection against host compromise.

A working virtual machine will change as it
is used.

Comparing an older baseline backup against
a subsequently modified original VM may
produce expected differences.

A difference in that situation does not
necessarily indicate backup corruption.

### Validation Status

Backup content comparison passed during LAB-001.

---

## 11. RUN-006: Snapshot Restoration

### Status

Proposed procedure — not yet performed.

### Purpose

Return the virtual machine to a previously
saved disk state following a configuration
error or unsuccessful maintenance change.

### Safety Warning

Restoring a snapshot may overwrite or discard
changes made after the selected recovery point.

Preserve required current data before initiating
a rollback.

### Proposed Procedure

1. Identify the reason for recovery.
2. Record the current failure or configuration issue.
3. Preserve relevant troubleshooting evidence.
4. Identify the intended recovery snapshot.
5. Preserve current data if required.
6. Gracefully shut down the guest if possible.
7. Verify that the intended VM is selected.
8. Review the selected snapshot details.
9. Use the snapshot restoration option in UTM.
10. Review and confirm the restoration operation.
11. Start the recovered virtual machine.
12. Perform post-recovery validation.
13. Record the outcome.

### Acceptance Criteria

- Correct recovery snapshot selected.
- Guest starts successfully.
- Expected operating system is accessible.
- Authorized authentication succeeds.
- Storage and network functionality are available.
- Expected baseline configuration is restored.
- Recovery results are documented.

---

## 12. RUN-007: Full Virtual Machine Recovery

### Status

Proposed procedure — not yet performed.

### Purpose

Recover a virtual machine from a separate
backup package if the original becomes
unavailable or unusable.

### Safety Requirements

- Preserve the verified baseline backup.
- Do not test directly against the only backup.
- Do not overwrite the original VM.
- Use a separate working copy.
- Avoid running identical VM copies concurrently
  on the same network.
- Verify host storage availability.
- Review UTM import and registration behavior
  before opening the recovery copy.

### Proposed Procedure

1. Identify the recovery requirement.
2. Locate the intended baseline backup.
3. Verify available host storage.
4. Create a separate working copy of the backup.
5. Verify the working copy against the backup.
6. Ensure the original VM is powered off.
7. Review virtual machine identity and network settings.
8. Register or open the working copy in UTM.
9. Use an isolated network for initial recovery testing.
10. Start the recovered guest.
11. Verify local console access.
12. Perform system and storage validation.
13. Enable authorized network access as appropriate.
14. Verify remote administration.
15. Record the recovery outcome and duration.

### Acceptance Criteria

- Original baseline backup remains unchanged.
- Recovery working copy starts successfully.
- Expected operating system is available.
- Authorized authentication succeeds.
- Required system resources are recognized.
- Root filesystem and LVM are operational.
- Required network connectivity is functional.
- Post-recovery results are documented.

Successful completion will establish recovery
capabilities beyond the initial content comparison.

---

## 13. RUN-008: Post-Recovery Validation

### Status

Proposed recovery validation procedure.

The individual inspection commands were used
during initial deployment, but have not yet
been used following a full restoration.

### System Validation

```bash
whoami
hostname
cat /etc/os-release
uname -r
uptime
nproc
free -h
```

### Storage Validation

```bash
lsblk
df -h
sudo pvs
sudo vgs
sudo lvs
```

### Network Validation

```bash
ip -br addr
ip route
resolvectl status
```

After confirming the intended network access:

```bash
getent hosts ubuntu.com
```

### Service Validation

```bash
systemctl --failed --no-pager
systemctl status ssh.socket --no-pager
```

### Security Validation

```bash
sudo aa-status
sudo ufw status verbose
sudo ss -tulnp
sudo sshd -T
```

### Package Database Validation

```bash
sudo dpkg --audit
sudo apt-get check
```

### Authentication Log Review

```bash
sudo journalctl -u ssh.service -n 50 --no-pager
```

### Time Synchronization

```bash
timedatectl status
```

Recovered security settings must be compared
with the intended recovery baseline.

A restored older VM may require new package
updates and security configuration changes
before returning to normal operation.

---

## 14. Recovery Decision Matrix

| Scenario | Recommended Initial Action |
| --- | --- |
| Incorrect configuration file | Investigate and restore the affected configuration |
| SSH authentication failure | Use direct UTM console access |
| Firewall-related SSH lockout | Use console access and correct firewall policy |
| Failed service | Inspect service status and logs |
| Failed package maintenance | Inspect package database and dependencies |
| Multiple configuration failures | Evaluate snapshot rollback |
| Guest filesystem failure | Preserve evidence and evaluate backup recovery |
| Original VM accidentally deleted | Evaluate separate local backup |
| Physical host storage failure | Recover from independent external backup |
| Suspected security compromise | Isolate affected system and preserve evidence |

Recovery should begin with the least disruptive
appropriate action.

A full virtual machine rollback is not always
necessary for a localized configuration error.

If compromise is suspected, preserve relevant
evidence before restoring or modifying the
affected environment.

## 15. Pre-Change Recovery Checklist

Before significant infrastructure or security
configuration changes:

- [ ] Confirm authorized access.
- [ ] Identify the intended target system.
- [ ] Document the existing configuration.
- [ ] Review relevant security findings.
- [ ] Verify available recovery artifacts.
- [ ] Preserve important current data.
- [ ] Confirm direct console access.
- [ ] Define rollback criteria.
- [ ] Review proposed commands.
- [ ] Establish post-change validation criteria.

For SSH or firewall configuration changes,
maintain the current authenticated session
and verify access through a separate session
before closing it.

## 16. Proposed Backup Schedule

| Event | Recommended Recovery Action |
| --- | --- |
| Initial Deployment | Establish baseline snapshot and backup |
| Before Major Configuration Changes | Create a current recovery point |
| Before Server Hardening | Preserve the pre-hardening configuration |
| After Successful Hardening | Create a validated hardened baseline |
| Before Major Storage Changes | Preserve required data and VM state |
| After Significant Project Milestones | Review and update backup inventory |
| Periodically | Verify backup integrity and test restoration |

This schedule represents a proposed operational
policy.

Automated backup scheduling has not been implemented.

## 17. Proposed Recovery Objectives

### Recovery Point Objective

RPO defines the maximum acceptable amount
of data loss expressed as a period of time.

Proposed laboratory objective:

Preserve significant completed project milestones
and create recovery points before major changes.

### Recovery Time Objective

RTO defines the target duration for restoring
required system functionality.

An initial measurable recovery time objective
will be established after completing a full
virtual machine restoration exercise.

No actual restoration time has been measured.

## 18. External Backup Strategy

The current local recovery design does not
provide independent physical storage protection.

Future implementation should evaluate the
3-2-1 backup principle:

- Maintain three copies of important data.
- Use two different storage media or independent
  storage arrangements.
- Maintain one copy in a separate location.

### Proposed Recovery Design

```mermaid
flowchart TD
    A[Original Virtual Machine]
    A --> B[Local Recovery Copy]
    A --> C[Independent External Backup]

    C -.-> D[Separate Location or Protected Storage]
```

External backups should be encrypted where
appropriate and protected from unauthorized
access and accidental modification.

Full virtual machine packages must not be
uploaded to the public GitHub portfolio.

## 19. Recovery Test Register

| Test ID | Recovery Test | Status |
| --- | --- | --- |
| REC-001 | Controlled guest shutdown | Pass |
| REC-002 | Powered-off snapshot creation | Pass |
| REC-003 | Snapshot visible in management interface | Pass |
| REC-004 | Separate local backup creation | Pass |
| REC-005 | Reported package size comparison | Pass |
| REC-006 | Recursive content comparison | Pass |
| REC-007 | Snapshot restoration | Deferred |
| REC-008 | Full backup restoration | Deferred |
| REC-009 | Post-restoration boot validation | Deferred |
| REC-010 | Post-restoration authentication | Deferred |
| REC-011 | Post-restoration network validation | Deferred |
| REC-012 | Independent external backup validation | Deferred |
| REC-013 | Recovery time measurement | Deferred |

The recovery test identifiers were organized
retrospectively from completed activities
and planned recovery exercises.

## 20. Recovery Exercise Record Template

Use the following template for future
restoration exercises.

| Field | Result |
| --- | --- |
| Recovery Test ID | Pending |
| Exercise Date | Pending |
| Recovery Scenario | Pending |
| Target Virtual Machine | Pending |
| Recovery Artifact | Pending |
| Recovery Start Time | Pending |
| Recovery Completion Time | Pending |
| Measured Recovery Duration | Pending |
| Guest Startup Result | Pending |
| Authentication Result | Pending |
| Storage Validation | Pending |
| Network Validation | Pending |
| Security Validation | Pending |
| Unexpected Issues | Pending |
| Final Result | Pending |

### Lessons Learned

To be completed after the recovery exercise.

## 21. Backup Security Standards

- Restrict access to virtual machine packages.
- Protect backup contents from unauthorized use.
- Keep private cryptographic keys confidential.
- Protect stored authentication information.
- Avoid publishing sensitive filesystem data.
- Preserve original recovery artifacts.
- Test recovery using separate working copies.
- Document backup creation and verification.
- Review application data access permissions.
- Store independent backups securely.
- Avoid destructive recovery actions without
  evaluating their consequences.

## 22. Recovery Limitations

At the conclusion of LAB-001:

- The original VM and backup reside on the same host.
- Independent external backup storage is unavailable.
- Full snapshot restoration has not been tested.
- Full backup restoration has not been tested.
- Recovery duration has not been measured.
- Automated backup scheduling is not configured.
- Guest disk encryption is not enabled.
- Backup metadata equivalence is not established.

These limitations must remain documented
until corrective actions and validation
have been completed.

## 23. Conclusion

LAB-001 established an initial recovery
foundation consisting of a powered-off disk
snapshot and a separate local virtual machine
backup.

The backup content comparison completed
successfully with exit code zero.

These artifacts support future controlled
security configuration and administration
exercises.

Full restoration testing, independent backup
storage and measurable disaster recovery
objectives remain future activities.

The recovery runbook will be updated as
additional recovery procedures are performed
and independently validated.

## Related Documentation

- [LAB-001 Technical Report](./README.md)
- [Laboratory Architecture](./architecture.md)
- [Implementation Log](./implementation-log.md)
- [Command Reference](./command-reference.md)
- [Security Findings Register](./security-findings.md)
- [Validation Report](./validation-report.md)
- [Home Lab Overview](../README.md)

## Technical References

- [UTM Documentation](https://docs.getutm.app/)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Linux Manual Pages](https://man7.org/linux/man-pages/)
- [NIST Computer Security Resource Center](https://csrc.nist.gov/)

---

Author: hethics

Document version: 1.0

Last updated: December 13, 2026
