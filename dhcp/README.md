
# DHCP Server Configuration and Administration

## Project Overview

This portion of the Active Directory home lab focused on implementing a centralized Dynamic Host Configuration Protocol (DHCP) service using Windows Server 2022.

The objective was to transition domain workstations from manually configured IPv4 settings to automatically assigned network configurations while maintaining existing Active Directory, DNS, Group Policy, and file-sharing services.

This implementation represents Phase 2, Part 2 of the simulated enterprise environment.

## Lab Environment

| Component | Configuration |
|---|---|
| Server Operating System | Windows Server 2022 |
| Client Operating System | Windows 11 Enterprise |
| Active Directory Domain | Turtle.local |
| Active Directory Site | USA-HQ |
| Virtualization Platform | VMware Workstation Pro |
| Virtual Network | VMnet8 (NAT) |
| Network Subnet | 192.168.41.0/24 |
| Domain Controller IP | 192.168.41.142 |
| Default Gateway | 192.168.41.2 |
| Client Workstation | TestComp01 |

## 1. Existing Infrastructure Assessment

Before implementing DHCP, the existing network configuration was reviewed to identify potential addressing conflicts and competing DHCP services.

The assessment confirmed that:

- The domain controller used a static IPv4 address.
- The domain controller hosted the existing DNS service.
- The virtual machines operated within a VMware NAT network.
- VMware's built-in DHCP service was enabled on VMnet8.
- The existing domain infrastructure was operational.

To prevent competing DHCP servers from distributing conflicting network configurations, VMware's DHCP service was disabled on VMnet8.

The NAT configuration and other virtual networks were left unchanged.

## 2. DHCP Server Installation and Authorization

The DHCP Server role was installed through the Windows Server Manager Add Roles and Features Wizard.

The installation included:

- DHCP Server role
- DHCP Server management tools
- Remote Server Administration Tools associated with DHCP

Following installation, the DHCP post-installation configuration wizard was used to create the required security groups and authorize the DHCP server within Active Directory.

Authorization allows the Windows DHCP server to operate as an approved DHCP provider within the domain environment.

## 3. IPv4 Scope Configuration

An IPv4 scope was created to manage dynamic address allocation for workstations located within the USA-HQ network.

### Scope Configuration

| Setting | Value |
|---|---|
| Scope Name | USA-HQ-Workstations |
| Network Address | 192.168.41.0 |
| Subnet Mask | 255.255.255.0 |
| Starting IP Address | 192.168.41.50 |
| Ending IP Address | 192.168.41.139 |
| Available Addresses | 90 |
| Lease Duration | 8 Days |
| Exclusions | None |
| Scope Status | Active |

The address pool was selected to avoid overlapping with known static infrastructure addresses, including the domain controller.

The domain controller retained its static IPv4 address to maintain consistent availability of essential domain services.

### DHCP Scope Options

| Option | Description | Value |
|---|---|---|
| 003 | Router | 192.168.41.2 |
| 006 | DNS Servers | 192.168.41.142 |
| 015 | DNS Domain Name | Turtle.local |

These options allow workstations to automatically obtain the network settings necessary for domain communication, internal DNS resolution, and access through the VMware NAT gateway.

## 4. Client Workstation Configuration

The Windows 11 domain workstation was transitioned from static network configuration to dynamic addressing.

The workstation's IPv4 properties were configured to:

- Obtain an IP address automatically.
- Obtain DNS server addresses automatically.

Administrative access was required to modify these settings because existing Group Policy restrictions prevented standard users from accessing the relevant Control Panel applet.

The configuration was completed using an administrative account without modifying or disabling the existing security policies.

The following commands were used to request and inspect the DHCP configuration:

```cmd
ipconfig /renew
ipconfig /all
```

### Assigned Network Configuration

| Setting | Result |
|---|---|
| DHCP Enabled | Yes |
| Assigned IPv4 Address | 192.168.41.50 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.41.2 |
| DHCP Server | 192.168.41.142 |
| DNS Server | 192.168.41.142 |
| Connection-Specific DNS Suffix | Turtle.local |

The resulting configuration confirmed that the workstation successfully obtained its network settings from the Windows DHCP server.

## 5. DHCP Lease Monitoring

The DHCP Management Console was used to inspect active address leases and verify that TestComp01 received an address from the configured IPv4 scope.

During verification, an additional DHCP lease was identified.

Investigation determined that the additional lease belonged to the physical host computer's VMware virtual network adapter rather than another domain workstation.

The host adapter was receiving the same DHCP-provided DNS and gateway settings intended for the virtual company infrastructure.

The VMware network configuration was adjusted to remove unnecessary direct host network participation while retaining NAT functionality.

Additional details are available in the associated troubleshooting report:

[Incident Report 006 — Unexpected DHCP Lease](../troubleshooting/006-unexpected-dhcp-lease.md)

## 6. Verification and Regression Testing

Following implementation, the environment was tested to confirm that DHCP functionality had not disrupted previously configured infrastructure.

### DNS Resolution

```cmd
nslookup turtle.local
```

The domain successfully resolved to the domain controller at 192.168.41.142.

### Gateway Connectivity

```cmd
ping 192.168.41.2
```

The virtual network gateway responded successfully with zero packet loss.

### Domain and Infrastructure Validation

The following functionality was checked after transitioning the workstation to DHCP:

| Validation Test | Result |
|---|---|
| DHCP Address Assignment | Passed |
| DHCP Lease Monitoring | Passed |
| Internal DNS Resolution | Passed |
| Gateway Connectivity | Passed |
| Domain User Authentication | Passed |
| Company Wallpaper Policy | Passed |
| Mapped Network Drive Access | Passed |
| Control Panel Restrictions | Passed |
| Virtual Workstation Internet Access | Passed |
| Physical Host Internet Access | Passed |
| Removal of Unexpected Host Lease | Passed |

The existing Active Directory, Group Policy, DNS, and file-sharing configurations remained operational.

## 7. Administrative and Security Considerations

Several administrative and security considerations were addressed during this implementation:

- Preventing competing DHCP services within the same virtual network.
- Maintaining static addressing for critical infrastructure.
- Restricting ordinary users from modifying workstation network settings.
- Distributing the internal DNS server through DHCP.
- Monitoring unexpected DHCP clients.
- Reducing unnecessary direct network connectivity between the physical host and virtual infrastructure.

Although the removal of the host virtual adapter improved network separation, VMware NAT still permits outbound communication.

Additional isolation controls will be required before introducing potentially harmful attack simulations into the environment.

## 8. Skills and Concepts Demonstrated

- Windows Server role installation and administration
- Active Directory DHCP authorization
- IPv4 scope creation and management
- DHCP lease administration
- DHCP scope option configuration
- Static and dynamic IP addressing
- VMware virtual network administration
- DNS and DHCP integration
- Network connectivity troubleshooting
- Group Policy validation
- Infrastructure regression testing
- Identification of unexpected network clients

## 9. Conclusion

The Windows Server DHCP service was successfully implemented within the simulated enterprise environment.

Domain workstations can now automatically receive IPv4 addresses and essential network configuration settings from a centrally managed DHCP server.

Existing infrastructure remained operational following the transition, demonstrating the successful integration of DHCP with Active Directory, DNS, Group Policy, and network file services.

## Future Improvements

- DHCP reservations for designated devices
- Additional DHCP scopes for future company networks
- DHCP relay configuration
- DHCP failover and redundancy
- DHCP logging and security monitoring
- Network segmentation and stronger lab isolation

These capabilities may be implemented as the simulated enterprise environment expands.
