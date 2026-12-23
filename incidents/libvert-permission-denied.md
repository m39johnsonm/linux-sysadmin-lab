# Incident 001 — Libvirt Permission Denied

## Summary

An unprivileged user was unable to connect to the system libvirt hypervisor despite being listed as a member of the libvirt group.

## Environment

- Host OS: Linux Mint
- Hypervisor: KVM/QEMU
- QEMU version: 8.2.2
- Libvirt version: 10.0.0

## Symptoms

Executing the following command resulted in a permission error:

```bash
virsh -c qemu:///system list --all
```

Error:

```text
Failed to connect socket to '/var/run/libvirt/libvirt-sock': Permission denied
```

## Diagnostic Procedure

The following commands were used to investigate account memberships, process credentials, socket permissions and device access:

```bash
id
id michael
getent group libvirt
getent group kvm
ls -l /var/run/libvirt/libvirt-sock
getfacl /dev/kvm
```

## Root Cause

The user account was listed in the libvirt group within the system account database. However, the existing login session did not contain the updated supplementary group membership.

The libvirt socket was owned by root and the libvirt group, with permissions set to 660.

Consequently, the current process lacked the required authorization.

## Resolution

A new shell was started with the appropriate group credentials:

```bash
newgrp libvirt
```

## Verification

```bash
id
virsh -c qemu:///system list --all
```

The hypervisor connection succeeded and returned an empty virtual machine inventory.

## Permanent Resolution

Log out of the desktop session and log back in to refresh session-wide group credentials. This remains to be verified.

## Lessons Learned

- Account database memberships and active process credentials can differ.
- Unix domain sockets enforce filesystem access permissions.
- Access control lists can grant device access independently of group membership.
- Administrative privileges should not be expanded unnecessarily.
- Diagnostic evidence should be collected before modifying system configuration.

## Permanent Resolution

A fresh login session successfully loaded the updated supplementary group membership.

Verification using `id` confirmed that the user's primary group remained unchanged while `libvirt` was present as a supplementary group.

The following command successfully connected to the system hypervisor without sudo or newgrp:

```bash
virsh -c qemu:///system list --all
```

## Status

Resolved — December 23, 2026.

Both temporary and session-wide resolutions have been verified. No configuration changes or additional privilege assignments were necessary.

## Service Level Agreement (SLA)

This incident was retrospectively evaluated against the simulated homelab service level agreement.

| Metric | Classification |
|---|---|
| Incident Priority | P3 — Medium |
| Impact | Low |
| Urgency | Medium |
| Affected Users | 1 |
| Production Services Affected | 0 |
| Response Time Target | 2 hours |
| Resolution Time Target | 24 hours |
| Service Restoration | Verified |
| Permanent Resolution | December 23, 2026 |
| SLA Compliance | Undetermined — precise timestamps unavailable |

### Priority Justification

The incident prevented the administrator from accessing the system hypervisor through an unprivileged session. However, no production services were interrupted, no data loss was observed, and a temporary workaround was available.

### Service Restoration

Administrative access was restored using `newgrp libvirt` without modifying system configuration or assigning additional privileges.

### Permanent Resolution

A fresh login session successfully inherited the correct supplementary group membership.

### SLA Assessment

The incident was successfully resolved. However, precise response and resolution durations were not recorded, preventing definitive SLA compliance verification.

### Process Improvement

Future incidents will record the following timestamps:

- Incident reported
- Initial response
- Investigation started
- Root cause identified
- Service restored
- Permanent resolution verified
- Incident closed

These timestamps will enable accurate measurement of response times, restoration times and SLA compliance.
