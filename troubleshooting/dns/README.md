# DNS Configuration and Troubleshooting — Active Directory Home Lab

## Project Overview

This project focuses on configuring, managing, and troubleshooting DNS within a Windows Server 2022 Active Directory environment.

The objective was to gain practical experience with DNS administration, including forward and reverse name resolution, DNS resource records, dynamic updates, caching, and Active Directory service discovery.

The project also explored how DNS supports network file sharing and Kerberos authentication within a domain environment.

All configurations and tests were performed in a virtualized home lab using VMware Workstation Pro.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Domain Controller | Windows Server 2022 |
| Client | Windows 11 Enterprise |
| Active Directory Domain | Turtle.local |
| Domain Controller IP | 192.168.41.142 |
| Windows 11 Client IP | 192.168.41.143 |
| Network | 192.168.41.0/24 |
| DNS Server | Windows Server 2022 |
| DNS Forwarder | 192.168.41.2 |

The Windows Server 2022 virtual machine hosted Active Directory Domain Services (AD DS), DNS, and SMB file-sharing services.

The Windows 11 Enterprise client was joined to Turtle.local and configured to use the domain controller as its DNS server.

## 1. DNS Infrastructure Configuration

The existing DNS infrastructure was inspected using Windows Server DNS Manager.

The Turtle.local forward lookup zone was configured with the following settings:

- **Zone Type:** Active Directory-integrated primary zone
- **Replication Scope:** All DNS servers on domain controllers within Turtle.local
- **Dynamic Updates:** Secure only
- **Zone Transfers:** Disabled

The existing forward lookup zone contained the domain controller's DNS records, client records, and service records automatically registered by Active Directory.

### Reverse Lookup Zone Configuration

A reverse lookup zone was created to support IP-address-to-hostname resolution.

**Configuration:**

- Zone: `41.168.192.in-addr.arpa`
- Network: `192.168.41.0/24`
- Zone Type: Active Directory-integrated primary
- Dynamic Updates: Secure only

PTR records were manually configured for the domain controller and Windows 11 client.

| IP Address | PTR Record Target |
|---|---|
| 192.168.41.142 | win-gm5bin9rd76.turtle.local |
| 192.168.41.143 | TestComp01.turtle.local |

Reverse resolution was verified from the Windows 11 client using:

```cmd
nslookup 192.168.41.142
nslookup 192.168.41.143
```

Both queries successfully returned the expected hostnames.

## 2. DNS Resource Record Management

Custom A and CNAME records were created to practice hostname resolution and DNS alias management.

### A Record Configuration

A test A record was created for a simulated file server.

**Hostname:** `lab-fileserver.turtle.local`

**Initial IP Address:** `192.168.41.150`

The record was subsequently modified to simulate changes to a server's IP address.

The final configured test address was `192.168.41.170`.

### CNAME Configuration

A CNAME record was created to provide an alternate hostname for the simulated file server.

| Record | Type | Target |
|---|---|---|
| lab-fileserver.turtle.local | A | 192.168.41.170 |
| files.turtle.local | CNAME | lab-fileserver.turtle.local |

The alias was verified from TestComp01 using:

```cmd
nslookup files.turtle.local
```

DNS successfully resolved the alias to the target hostname and its associated IP address.

This exercise demonstrated how CNAME records allow administrators to maintain a consistent service name while changing the underlying host's IP address.

**Note:** The test file server was represented by DNS records only. No actual machine was configured at the simulated IP addresses.

## 3. DNS Cache Troubleshooting

A controlled troubleshooting scenario was performed to demonstrate how stale DNS records can affect client name resolution.

### Scenario

The simulated file server's A record was changed from `192.168.41.160` to `192.168.41.170`.

However, the Windows 11 client had previously cached the old address.

The authoritative DNS server returned the updated address, while the client's local DNS cache continued to contain the previous address.

### Investigation

The following commands were used to compare the authoritative DNS response with the client's cached information:

```cmd
nslookup lab-fileserver.turtle.local 192.168.41.142
ipconfig /displaydns
```

**Observed results:**

| Source | Returned IP Address |
|---|---|
| DNS Server | 192.168.41.170 |
| Windows 11 DNS Cache | 192.168.41.160 |

The DNS record's Time to Live (TTL) was configured for one hour, allowing Windows to retain the earlier response until expiration.

### Resolution

The client resolver cache was cleared using:

```cmd
ipconfig /flushdns
```

A new hostname lookup was performed using PowerShell:

```powershell
[System.Net.Dns]::GetHostAddresses("lab-fileserver.turtle.local")
```

The lookup successfully returned `192.168.41.170`.

### Outcome

The exercise demonstrated how to distinguish between DNS server configuration and client-side caching issues.

It also reinforced the importance of validating DNS changes using both direct DNS queries and Windows' normal hostname-resolution mechanisms.

## 4. External DNS Resolution

The domain controller's DNS server was configured to forward external DNS queries to `192.168.41.2`, the VMware network gateway.

Root hints were also present, with fallback enabled if forwarders became unavailable.

External DNS resolution was verified using:

```powershell
Resolve-DnsName microsoft.com -Type A -Server 192.168.41.142
```

The configured forwarder was also tested directly:

```powershell
Resolve-DnsName microsoft.com -Type A -Server 192.168.41.2
```

Both queries successfully returned an IPv4 address.

These tests verified external name resolution through the domain controller and confirmed that the configured upstream resolver could answer external DNS queries.

## 5. Active Directory Service Discovery

DNS Service (SRV) records were examined to understand how domain-joined computers discover Active Directory services.

The following records were identified in the Turtle.local DNS zone:

| Service | Protocol | Port |
|---|---|---|
| LDAP | TCP | 389 |
| Kerberos | TCP | 88 |
| Global Catalog | TCP | 3268 |
| Kerberos Password Change | TCP | 464 |

The LDAP service record was tested from TestComp01 using:

```cmd
nslookup -type=SRV _ldap._tcp.turtle.local
```

The query successfully identified the domain controller as the advertised LDAP service provider.

This demonstrated the role of DNS SRV records in Active Directory domain controller discovery.

## 6. DNS and SMB Integration

The final exercise examined how DNS supports access to file-sharing services in an Active Directory environment.

The domain controller hosted an existing SMB share:

**Share Name:** `Shared Folder`

**Local Path:** `C:\Shared Folder`

Share-level permissions were inspected using:

```powershell
Get-SmbShareAccess -Name "Shared Folder"
```

The configuration granted Full access to the built-in Administrators group and Change access to Domain Users, with NTFS permissions providing additional access control.

### DNS-Based File Share Access

SMB connectivity was verified from TestComp01 using both the server's short hostname and fully qualified domain name:

```text
\\WIN-GM5BIN9RD76\Shared Folder
\\WIN-GM5BIN9RD76.turtle.local\Shared Folder
```

Both paths successfully opened the existing file share.

### Kerberos Authentication Verification

The domain controller's registered computer names and Service Principal Names (SPNs) were inspected using:

```cmd
netdom computername WIN-GM5BIN9RD76 /enumerate:ALLNAMES
setspn -L WIN-GM5BIN9RD76
```

After accessing the SMB share, Kerberos tickets were inspected on TestComp01:

```cmd
klist
```

A CIFS service ticket was identified for:

`cifs/WIN-GM5BIN9RD76.turtle.local`

The ticket used AES-256 encryption, providing evidence that the client obtained a Kerberos service ticket for the SMB service.

### Configuration Considerations

A custom SMB hostname was considered but not implemented on the domain controller.

Because the server also hosted Active Directory Domain Services, modifying its alternate computer names or authentication configuration was considered unnecessary for this exercise.

The actual file service was therefore tested using the domain controller's existing fully qualified hostname.

## Key Skills Demonstrated

- Windows Server 2022 DNS administration
- Active Directory-integrated DNS zone management
- Forward and reverse DNS configuration
- A, PTR, CNAME, and SRV record management
- Secure dynamic DNS updates
- DNS troubleshooting with nslookup and PowerShell
- DNS client caching and TTL behavior
- DNS forwarding and external name resolution
- SMB share connectivity and permissions
- Kerberos ticket and SPN inspection

## Conclusion

This project provided hands-on experience administering DNS in a Windows Server 2022 Active Directory environment.

Beyond configuring DNS records, the exercises demonstrated how DNS interacts with domain controller discovery, client name resolution, file-sharing services, and Kerberos authentication.

The stale DNS cache scenario also provided practical troubleshooting experience, including identifying discrepancies, isolating their cause, applying a corrective action, and verifying the result.

Future lab work will expand into Active Directory Sites and Services, domain controller replication, and additional Windows Server infrastructure administration.

