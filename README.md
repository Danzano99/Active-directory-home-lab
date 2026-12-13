# Active Directory Home Lab

## Project Overview

This project documents the development of a virtualized Windows Active Directory environment designed to simulate a small enterprise network.

The purpose of this lab is to develop hands-on experience with Windows Server administration, identity and access management, Group Policy, file sharing, and security troubleshooting.

The lab is an ongoing learning project. New configurations, administrative exercises, and troubleshooting case studies will be documented as they are completed.

## Lab Environment

| Component | Technology |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Domain Controller | Windows Server 2022 |
| Client Workstation | Windows 11 Enterprise |
| Active Directory Domain | Turtle.local |
| Directory Services | Active Directory Domain Services |
| Policy Management | Group Policy Management |
| File Sharing | SMB and NTFS |
| Storage Management | File Server Resource Manager |
| Administration | PowerShell, ADUC, Event Viewer |

## Active Directory Structure

The domain is organized into three geographical regions:

- USA
- Europe
- Asia

The USA region currently contains departmental organizational units for IT, Accounting, HR, Sales, and Management.

Security groups are used to manage employee membership and access to departmental resources.

### Group-Based Access Control

The lab uses the AGDLP model:

**Accounts → Global Groups → Domain Local Groups → Permissions**

For example, IT employees are members of `GG_USA_IT`, which is nested inside `DL_IT_Modify`. The Domain Local group is assigned Modify permissions on the IT shared folder.

This allows permissions to be managed through group membership rather than individual user accounts.

## Implemented Features

### Active Directory Domain Services
- Deployed a Windows Server 2022 domain controller
- Established an Active Directory domain
- Joined a Windows 11 Enterprise workstation to the domain
- Created regional and departmental organizational units
- Created domain user and computer accounts
- Configured Global and Domain Local security groups
- Implemented nested group membership

### Group Policy
- Configured a centralized desktop wallpaper policy
- Deployed a mapped network drive
- Implemented and tested Control Panel restrictions
- Configured removable-storage restrictions for testing
- Verified policy application across different user accounts
- Configured administrative exclusions from restrictive policies

### File Sharing and Permissions
- Created and configured an SMB network share
- Configured share and NTFS permissions
- Implemented group-based access control
- Implemented department-specific folder access
- Tested authorized and unauthorized access using different employee accounts

### File Server Resource Manager (FSRM)
- Created and configured file storage quotas
- Configured quota notification thresholds
- Implemented and tested file-screening restrictions
- Investigated quota management and file-screening issues

### DNS Configuration and Administration
- Configured and verified forward and reverse DNS resolution
- Created and managed DNS resource records
- Investigated DNS caching and TTL behavior
- Verified DNS forwarders and external name resolution
- Examined Active Directory service discovery
- Investigated DNS, SMB, and Kerberos integration

[DNS Configuration and Administration Documentation](dns/README.md)

### Active Directory Sites and Services
- Configured a headquarters site within Active Directory
- Created and associated an IPv4 subnet with the site
- Verified domain controller and client site membership
- Validated site-aware domain controller discovery
- Performed regression testing of existing domain resources

[Active Directory Sites and Services Documentation](sites-and-services/README.md)

### DHCP Server Configuration and Administration
- Installed and authorized a Windows Server DHCP service within Active Directory
- Created and activated an IPv4 scope
- Configured DHCP address pools, lease durations, and scope options
- Transitioned a domain workstation from static to dynamic network configuration
- Verified DHCP address assignment and monitored active leases
- Disabled VMware DHCP on the lab network to prevent competing DHCP services
- Identified and resolved unintended DHCP participation by the physical host
- Validated DNS resolution, gateway connectivity, and existing domain services

[DHCP Server Configuration and Administration Documentation](dhcp/README.md)

## Troubleshooting and Lessons Learned

During the development of this lab, several infrastructure and configuration issues required investigation, troubleshooting, and corrective action.

### 001 — FSRM File Screening

Identified a file-screening rule that prevented an administrator from restoring a JPG file to a shared folder despite having sufficient NTFS permissions.

[View Troubleshooting Report](troubleshooting/001-fsrm-file-screening.md)

### 002 — Group Policy Administrative Lockout

Investigated a restrictive Group Policy that unintentionally affected the Domain Administrator account. Corrected the policy scope to restore administrative access while maintaining restrictions for intended users.

[View Troubleshooting Report](troubleshooting/002-gpo-administrator-lockout.md)

### 003 — Network Drive Mapping

Troubleshot a network drive that appeared connected through Command Prompt but was not accessible through File Explorer. Investigated the drive mapping configuration and verified successful access following remediation.

[View Troubleshooting Report](troubleshooting/003-network-drive-mapping.md)

### 004 — FSRM Management Console Failure

Investigated errors involving the FSRM management console, quota configuration, and PowerShell quota enumeration.

[View Troubleshooting Report](troubleshooting/004-fsrm-management-failure.md)

### 005 — DNS Cache Troubleshooting

Investigated DNS caching and its effect on name-resolution behavior, reinforcing the importance of distinguishing cached information from current DNS resource records.

[View Troubleshooting Report](troubleshooting/005-dns-cache-troubleshooting.md)

### 006 — Unexpected DHCP Lease

Investigated an unexpected DHCP client and identified the physical host's VMware virtual network adapter as the source. Removed unnecessary direct host network connectivity while preserving DHCP functionality, NAT, and existing domain services.

[View Troubleshooting Report](troubleshooting/006-unexpected-dhcp-lease.md)

---

Detailed troubleshooting reports are maintained within the [troubleshooting directory](troubleshooting/). These reports document observed behavior, investigation procedures, root causes, corrective actions, and verification where applicable.

## Future Development

The long-term objective of this project is to develop a functional simulated enterprise environment that supports both IT infrastructure administration and cybersecurity operations.

Planned areas of development include:

- Windows security auditing and event logging
- Advanced Group Policy administration
- User and computer account lifecycle management
- Additional servers and workstations
- Enterprise network segmentation
- System and service hardening
- Centralized log collection and monitoring
- Security Information and Event Management (SIEM) integration
- Controlled attack simulations within an appropriately isolated environment
- Threat detection and incident response exercises

Future implementations will continue to follow a structured approach involving configuration, validation, troubleshooting, and technical documentation.

## Disclaimer

This project is an isolated educational home lab. It is not a production enterprise deployment. All accounts and resources used for testing are part of the simulated environment.
