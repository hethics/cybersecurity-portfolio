# LAB-001: Virtual Cybersecurity Lab Deployment

## Project Information

| Field | Details |
| --- | --- |
| Project ID | LAB-001 |
| Category | IT Infrastructure |
| Difficulty | Beginner |
| Status | In Progress |
| Implementation Date | Not Started |
| Estimated Duration | 2–3 Hours |

## Objective

Deploy a controlled virtual environment suitable for
Linux administration, networking, cybersecurity
training and future security monitoring projects.

## Skills to Develop

- Virtualization
- Hardware resource allocation
- Operating system installation
- Linux administration
- Virtual networking
- Technical troubleshooting
- Technical documentation

## Host Hardware

| Component | Specification |
| --- | --- |
| Host Computer | MacBook Pro 13-inch, 2022 |
| Processor | Apple M2 |
| CPU Architecture | ARM64 / AArch64 |
| CPU Cores | 8 |
| Unified Memory | 8 GB |
| Available Storage | 124.13 GB at initial assessment |
| Operating System | macOS Tahoe 26.5.1 |
| Startup Disk | Macintosh HD |

### Hardware Assessment

The host supports native Apple Silicon virtualization.

The available memory is suitable for running a single
lightweight Linux virtual machine. Multiple concurrent
virtual machines and resource-intensive security
monitoring platforms will require further assessment.

### Planned Resource Allocation

| Resource | Allocation |
| --- | --- |
| Virtual CPUs | 2 |
| Virtual Memory | 2 GB |
| Virtual Storage | 30 GB |
| Guest Operating System | Ubuntu Server 24.04 LTS ARM64 |
| Hypervisor | UTM |
| Virtualization Backend | Apple Virtualization |
| Network Mode | Shared Network (NAT) |

## Proposed Technologies

- UTM virtualization
- Ubuntu Server
- Linux command-line tools
- Controlled virtual networking

## Implementation Checklist

- [ ] Confirm host device is suitable for lab use.
- [x] Document host hardware specifications.
- [ ] Verify operating system compatibility.
- [ ] Install a compatible hypervisor.
- [ ] Download Ubuntu Server.
- [ ] Create the virtual machine.
- [ ] Configure CPU, memory and storage.
- [ ] Configure virtual networking.
- [ ] Install Ubuntu Server.
- [ ] Create an administrative account.
- [ ] Install system updates.
- [ ] Verify system operation.
- [ ] Verify authorized network connectivity.
- [ ] Establish a recoverable clean baseline.
- [ ] Document the final configuration.
- [ ] Complete testing and validation.

## Testing and Validation

| Test | Expected Result | Actual Result |
| --- | --- | --- |
| VM startup | Successful boot | Pending |
| User authentication | Successful login | Pending |
| Network configuration | Correct IP configuration | Pending |
| Network connectivity | Authorized connectivity | Pending |
| System updates | Successful installation | Pending |
| Baseline recovery | Recoverable configuration | Pending |

## Implementation Results

Pending implementation.

## Problems and Solutions

Pending implementation.

## Lessons Learned

Pending implementation.

## Security Considerations

- Use a controlled virtual network.
- Use unique authentication credentials.
- Avoid exposing unnecessary network services.
- Maintain a recoverable system baseline.
- Exclude sensitive information from documentation.
- Use only hardware cleared for lab deployment.

## References

- [UTM](https://mac.getutm.app/)
- [Ubuntu Server](https://ubuntu.com/server)

---

[Return to Home Lab](../README.md)

[Return to Main Portfolio](../../README.md)
