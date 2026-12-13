# Incident Report 006 — Unexpected DHCP Lease

## Incident Overview

| Field | Details |
|---|---|
| Incident ID | 006 |
| Date | December 12, 2026 |
| Category | DHCP / Virtual Networking |
| Severity | Low |
| Status | Resolved |
| Affected Infrastructure | VMware VMnet8 / Windows DHCP Server |
| Detection Method | Administrative Lease Review |

## 1. Issue Description

Following the installation and configuration of Windows Server DHCP, the DHCP Management Console was reviewed to verify successful address allocation to the domain workstation.

Two active DHCP leases were identified despite only one intended dynamically addressed virtual workstation being present within the environment.

| IP Address | Device | Initial Status |
|---|---|---|
| 192.168.41.50 | TestComp01 | Expected |
| 192.168.41.51 | Physical host | Unexpected |

The additional DHCP lease required investigation to determine whether it represented an unintended network client or a configuration issue.

## 2. Expected Behavior

The Windows DHCP server was intended to distribute network configurations to virtual workstations within the simulated enterprise environment.

The domain controller was expected to retain its static IPv4 configuration, and the physical host was not intended to receive network settings from the lab DHCP server.

## 3. Investigation

The DHCP Management Console was used to identify the unexpected client's assigned IPv4 address and reported hostname.

The physical host was investigated as a potential source because VMware's host virtual network adapter remained connected to VMnet8.

The following commands were executed on the physical host:

```cmd
hostname
ipconfig /all
```

The VMware VMnet8 adapter configuration revealed the following:

| Setting | Observed Value |
|---|---|
| DHCP Enabled | Yes |
| IPv4 Address | 192.168.41.51 |
| DHCP Server | 192.168.41.142 |
| DNS Server | 192.168.41.142 |
| Default Gateway | 192.168.41.2 |
| DNS Suffix | Turtle.local |

The reported hostname and network configuration matched the unexpected DHCP lease.

This confirmed that the physical host's VMware virtual network adapter was the source of the additional lease.

## 4. Root Cause

VMware's Virtual Network Editor was configured to connect a host virtual adapter to VMnet8.

The host adapter was also configured to obtain its IPv4 settings dynamically.

After VMware's built-in DHCP service was disabled and Windows Server DHCP was introduced, the host adapter was able to request and receive a DHCP lease from the newly configured Windows DHCP server.

The DHCP server was operating as designed. The issue originated from unintended participation of the host virtual adapter in the simulated enterprise network.

## 5. Potential Impact

No confirmed network outage or unauthorized access occurred.

However, the configuration introduced several potential concerns:

- The physical host received internal lab DNS settings.
- The physical host received an additional default gateway through its virtual adapter.
- The additional configuration could interfere with host DNS resolution or routing.
- The physical host maintained unnecessary direct connectivity to the virtual company network.
- The unexpected client complicated DHCP lease monitoring and network inventory.

These concerns were particularly relevant to the planned expansion of the environment into cybersecurity monitoring and attack simulation.

## 6. Resolution

The VMware VMnet8 network configuration was adjusted to remove direct host virtual adapter participation.

The corrective procedure included releasing the host adapter's DHCP lease and modifying the network configuration through the VMware Virtual Network Editor.

The following setting was disabled:

- Connect a host virtual adapter to this network

The following configurations were retained:

- VMware NAT networking
- Existing VMnet8 subnet
- Windows Server DHCP service
- Existing IPv4 scope and scope options
- Domain controller static IPv4 configuration

VMware's built-in DHCP service remained disabled.

The corrective action did not require changes to Active Directory, Group Policy, DNS, or the Windows DHCP scope.

## 7. Verification

Following remediation, the virtual workstation's network connectivity and existing domain services were tested.

### DNS Resolution

```cmd
nslookup turtle.local
```

Result: The domain successfully resolved to 192.168.41.142.

### Gateway Connectivity

```cmd
ping 192.168.41.2
```

Result: Four successful replies with zero packet loss.

### Additional Validation

| Test | Result |
|---|---|
| Unexpected DHCP Lease Removed | Passed |
| Workstation DHCP Functionality | Passed |
| Internal DNS Resolution | Passed |
| Gateway Connectivity | Passed |
| Physical Host Internet Access | Passed |
| Virtual Workstation Internet Access | Passed |
| Existing Group Policy Functionality | Passed |
| Network File Share Accessibility | Passed |

The unintended DHCP lease was removed without disrupting the existing infrastructure.

## 8. Preventive Measures

- Review virtual network adapter configurations before introducing new network services.
- Confirm the intended DHCP clients within each network segment.
- Monitor active address leases following infrastructure changes.
- Maintain static addressing for essential infrastructure.
- Remove unnecessary direct host connectivity to simulated enterprise networks.
- Implement stronger network isolation before conducting attack simulations.

## 9. Lessons Learned

This incident demonstrated that virtual network infrastructure may contain additional network interfaces beyond those belonging to the virtual machines themselves.

A DHCP server does not inherently distinguish between domain workstations and other eligible clients connected to the same network segment.

Reviewing DHCP leases and correlating client information with local network configurations allowed the unexpected device to be identified without unnecessary changes to the DHCP service.

The incident also reinforced the importance of understanding virtualization network boundaries and validating existing infrastructure following administrative changes.
