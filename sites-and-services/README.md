
# Active Directory Sites and Services — Active Directory Home Lab

## Project Overview

This project documents the configuration and verification of Active Directory Sites and Services within a Windows Server 2022 environment.

The objective was to establish a defined headquarters site, associate the existing network subnet with that site, and verify that domain-joined systems could correctly identify their network location and discover the domain controller.

This configuration establishes a foundation for future expansion into a geographically distributed enterprise environment.

All exercises were performed in a virtualized home lab using VMware Workstation Pro.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Server | Windows Server 2022 |
| Client | Windows 11 Enterprise |
| Active Directory Domain | `Turtle.local` |
| Domain Controller | `WIN-GM5BIN9RD76` |
| Domain Controller IP | `192.168.41.142` |
| Client Hostname | `TestComp01` |
| Client IP | `192.168.41.143` |
| Network | `192.168.41.0/24` |
| Network Configuration | VMware NAT |
| Active Directory Site | `USA-HQ` |

---

## 1. Existing Infrastructure Assessment

The existing Active Directory site configuration was examined using Active Directory Sites and Services.

The domain controller was located within the automatically generated `Default-First-Site-Name` site.

Network configuration was inspected on the domain controller and client workstation using:

```cmd
ipconfig /all
```

Both systems were confirmed to reside within the `192.168.41.0/24` network.

This information was used to determine the appropriate subnet association for the headquarters site.

---

## 2. Active Directory Site Configuration

The existing default site was renamed rather than creating an additional site, allowing the domain controller to remain within its existing site object.

| Setting | Configuration |
|---|---|
| Original Site | `Default-First-Site-Name` |
| Updated Site | `USA-HQ` |

The configuration represents the headquarters of the simulated organization.

### Sites vs. Organizational Units

The existing Active Directory domain contains organizational units representing geographical regions and departments.

Organizational units and Active Directory sites serve different purposes:

- Organizational units provide logical organization, administrative delegation, and Group Policy management.
- Active Directory sites represent network topology and support domain controller discovery and replication management.

This distinction becomes increasingly important as an organization expands across multiple network locations.

---

## 3. Subnet Configuration

A subnet object was created through Active Directory Sites and Services and associated with the headquarters site.

| Setting | Value |
|---|---|
| Network Prefix | `192.168.41.0/24` |
| Subnet Mask | `255.255.255.0` |
| Associated Site | `USA-HQ` |

Active Directory uses subnet associations to help determine the site membership of domain-connected systems based on their IP addresses.

No changes were made to the existing IP addressing, DNS configuration, or VMware network configuration.

**Outcome:** The existing virtual network was successfully associated with the headquarters site.

---

## 4. Site Membership and Domain Controller Discovery

### Domain Controller Verification

The domain controller's site membership was verified using:

```cmd
nltest /dsgetsite
```

Result:

```text
USA-HQ
The command completed successfully
```

### Client Workstation Verification

The same command was executed on the domain-joined Windows 11 workstation:

```cmd
nltest /dsgetsite
```

Result:

```text
USA-HQ
The command completed successfully
```

Both systems successfully identified their Active Directory site.

### Domain Controller Discovery

Domain controller discovery was tested from the client workstation using:

```cmd
nltest /dsgetdc:Turtle.local /force
```

The command returned the following relevant information:

| Setting | Result |
|---|---|
| Domain Controller | `WIN-GM5BIN9RD76.Turtle.local` |
| DC Address | `192.168.41.142` |
| Domain Name | `Turtle.local` |
| DC Site Name | `USA-HQ` |
| Client Site Name | `USA-HQ` |
| Command Status | Successful |

**Outcome:** The workstation successfully discovered the domain controller, and both systems were associated with the expected Active Directory site.

---

## 5. Regression Testing

Previously configured domain resources were checked to determine whether the site configuration changes disrupted existing functionality.

| Test | Result |
|---|---|
| Domain controller discovery | Passed |
| Domain controller site membership | Passed |
| Client site membership | Passed |
| Mapped S: network drive accessibility | Passed |
| Shared wallpaper file accessibility | Passed |
| Existing Group Policy wallpaper | Visually verified |

The existing mapped network drive remained accessible, and the configured company wallpaper remained visible on the Windows 11 workstation.

No configuration issues were encountered during implementation or verification.

---

## 6. Administrative and Security Considerations

Correctly configured Active Directory sites and subnets support:

- Site-aware domain controller discovery.
- Efficient access to local domain resources in multi-site environments.
- Replication management between geographically distributed domain controllers.
- Infrastructure troubleshooting and network topology documentation.

Active Directory sites do not independently enforce network isolation or access restrictions. Network segmentation, firewall rules, permissions, and other security controls must be implemented separately.

Additional sites and inter-site replication were not configured during this exercise because the current environment contains only one domain controller.

---

## 7. Key Skills Demonstrated

**Windows Server Administration**
- Active Directory Sites and Services administration
- Active Directory site configuration
- Subnet object creation and association

**Networking and Active Directory**
- IPv4 subnet identification
- Active Directory network topology
- Site-aware domain controller discovery
- Logical and network-based infrastructure organization

**Diagnostics and Verification**
- Network configuration inspection using `ipconfig`
- Site membership verification using `nltest`
- Domain controller discovery verification
- Regression testing of existing domain resources

**Documentation**
- Infrastructure configuration documentation
- Administrative change verification
- Technical validation and reporting

---

## 8. Conclusion

This project successfully transitioned the existing Active Directory environment from its default site configuration to a defined headquarters site.

The domain controller and client workstation correctly identified their site membership, and domain controller discovery completed successfully.

Regression testing confirmed that previously configured network resources remained accessible and that the existing company wallpaper remained intact.

This configuration establishes a foundation for future enterprise infrastructure expansion while maintaining the functionality of the existing environment.

## Future Improvements

Potential future exercises include:

- Creating additional geographical sites.
- Configuring separate network subnets for branch offices.
- Deploying additional domain controllers.
- Configuring site links and replication schedules.
- Investigating replication failures.
- Exploring security monitoring across distributed infrastructure.
