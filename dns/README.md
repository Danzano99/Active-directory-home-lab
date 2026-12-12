# DNS Configuration and Administration — Active Directory Home Lab

## Project Overview

This project documents the configuration, administration, and troubleshooting of DNS within a Windows Server 2022 Active Directory environment.

The objective was to develop practical Windows Server administration skills by exploring how DNS supports domain-joined workstations, Active Directory service discovery, hostname resolution, and network resources.

The project involved configuring DNS zones and resource records, investigating DNS caching behavior, testing external name resolution, and examining how DNS interacts with SMB file sharing and Kerberos authentication.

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
| DNS Server | Windows Server 2022 Domain Controller |
| DNS Forwarder | `192.168.41.2` |

The Windows Server virtual machine hosted Active Directory Domain Services (AD DS), DNS, and an existing SMB file share.

The Windows 11 Enterprise client was joined to the domain and configured to use the domain controller for DNS resolution.

---

## 1. DNS Infrastructure

### Forward Lookup Zone

The existing `Turtle.local` forward lookup zone was examined through DNS Manager.

The zone was configured with the following settings:

| Setting | Configuration |
|---|---|
| Zone Type | Active Directory-integrated primary |
| Replication Scope | DNS servers on domain controllers within Turtle.local |
| Dynamic Updates | Secure only |
| Zone Transfers | Disabled |

The zone contained DNS records registered by Active Directory and domain-joined computers, including host records and service records used for domain controller discovery.

**Administrative considerations:**

- AD-integrated DNS zones store their data within Active Directory and support replication through AD DS.
- Secure dynamic updates allow authenticated domain members to register and update permitted DNS records.
- Disabling zone transfers prevents unrestricted transfers of the zone database to other DNS servers.

These settings provided a foundation for managing DNS within the domain.

### Reverse Lookup Zone

A reverse lookup zone was created to support resolving IP addresses back to hostnames.

**Zone configuration:**

| Setting | Value |
|---|---|
| Network | `192.168.41.0/24` |
| Zone Name | `41.168.192.in-addr.arpa` |
| Zone Type | Active Directory-integrated primary |
| Dynamic Updates | Secure only |

PTR records were configured for the domain controller and client workstation.

| IP Address | PTR Record |
|---|---|
| `192.168.41.142` | `WIN-GM5BIN9RD76.turtle.local` |
| `192.168.41.143` | `TestComp01.turtle.local` |

**Verification:**

```cmd
nslookup 192.168.41.142
nslookup 192.168.41.143
```

Both queries successfully resolved to the expected hostnames.

**Outcome:** Forward and reverse DNS resolution were configured and verified within the lab environment.

---

## 2. DNS Resource Record Management

To gain experience managing DNS records, I created custom A and CNAME records for a simulated file server.

### A Record Configuration

A new host record was created with the following information:

| Setting | Value |
|---|---|
| Record Name | `lab-fileserver.turtle.local` |
| Record Type | A |
| Initial Address | `192.168.41.150` |
| Final Address | `192.168.41.170` |

The record was modified during subsequent exercises to simulate changes to a server's network address.

These changes provided opportunities to examine DNS resolution and caching behavior following administrative updates.

### CNAME Record Configuration

A canonical name (CNAME) record was created to provide an alternate hostname for the simulated file server.

| Record | Type | Value |
|---|---|---|
| `lab-fileserver.turtle.local` | A | `192.168.41.170` |
| `files.turtle.local` | CNAME | `lab-fileserver.turtle.local` |

**Verification:**

```cmd
nslookup files.turtle.local
```

The query successfully resolved the alias to the target hostname and its associated IP address.

**Outcome:** Successfully created and verified DNS host and alias records.

**Important:** The simulated file server existed only as a DNS record. No actual server was assigned `192.168.41.170`, and the CNAME was not configured as a functioning SMB service endpoint.

---

## 3. DNS Caching and Troubleshooting

A controlled troubleshooting exercise was performed to investigate how DNS caching can affect hostname resolution following a record update.

### Scenario

The A record for `lab-fileserver.turtle.local` was changed from:

`192.168.41.160` → `192.168.41.170`

After the update, the authoritative DNS server returned the new address, while the Windows 11 client continued storing the previous address in its local DNS resolver cache.

### Investigation

The authoritative DNS response was checked using:

```cmd
nslookup lab-fileserver.turtle.local 192.168.41.142
```

The Windows client DNS cache was inspected using:

```cmd
ipconfig /displaydns
```

The results showed:

| Source | Returned Address |
|---|---|
| DNS Server | `192.168.41.170` |
| Client DNS Cache | `192.168.41.160` |

The A record had a configured Time to Live (TTL) of one hour, allowing the client to retain the previously resolved address until its cache lifetime expired.

### Resolution

The client resolver cache was cleared using:

```cmd
ipconfig /flushdns
```

A new hostname lookup was performed using PowerShell:

```powershell
[System.Net.Dns]::GetHostAddresses("lab-fileserver.turtle.local") |
    Select-Object IPAddressToString
```

The client successfully returned the updated address:

```text
192.168.41.170
```

### Lessons Learned

This exercise demonstrated that an authoritative DNS server can contain the correct information while a client continues using an earlier cached response.

It also reinforced the importance of comparing direct DNS queries against the client's normal hostname-resolution behavior when troubleshooting DNS discrepancies.

**Detailed documentation:**

[Incident Report 005 — DNS Cache Troubleshooting](../troubleshooting/005-dns-cache-troubleshooting.md)

---

## 4. External DNS Resolution and Forwarders

The domain controller's DNS configuration was examined to understand how DNS queries for external domains are resolved.

### DNS Forwarder Configuration

The DNS server was configured to forward external queries to:

`192.168.41.2`

This address represented the VMware NAT network's DNS forwarding service.

Root hints were also available for fallback resolution if the configured forwarder became unavailable.

### Verification

External DNS resolution was tested through the domain controller:

```powershell
Resolve-DnsName microsoft.com -Type A -Server 192.168.41.142
```

The upstream DNS forwarding service was tested directly:

```powershell
Resolve-DnsName microsoft.com -Type A -Server 192.168.41.2
```

Both queries successfully returned IPv4 addresses.

**Outcome:** Confirmed that the domain controller could resolve external hostnames and that the configured upstream resolver responded to DNS queries.

This exercise demonstrated how an internal DNS server can manage an organization's domain-specific records while forwarding other queries to an upstream resolver.

---

## 5. Active Directory Service Discovery

Active Directory depends on DNS service (SRV) records to help domain-joined computers locate domain controllers and related services.

I examined the SRV records registered in the `Turtle.local` DNS zone.

### Identified Services

| Service | Protocol | Port |
|---|---|---|
| LDAP | TCP | 389 |
| Kerberos | TCP | 88 |
| Global Catalog | TCP | 3268 |
| Kerberos Password Change | TCP | 464 |

### Verification

The LDAP service record was queried from the Windows 11 client:

```cmd
nslookup -type=SRV _ldap._tcp.turtle.local
```

The query successfully identified the domain controller as an advertised LDAP service provider.

**Outcome:** Verified that DNS contained the service records needed for Active Directory service discovery.

This exercise demonstrated why correctly functioning DNS is essential to domain authentication and the discovery of Active Directory services.

---

## 6. DNS, SMB, and Kerberos Integration

The final exercise explored how DNS name resolution interacts with network file sharing and authentication within an Active Directory domain.

The domain controller already hosted an SMB file share, which provided an opportunity to test file access using domain-based hostnames.

### Existing SMB Configuration

| Setting | Value |
|---|---|
| Server | `WIN-GM5BIN9RD76` |
| Share | `Shared Folder` |
| Local Path | `C:\Shared Folder` |

Share-level access permissions were inspected using:

```powershell
Get-SmbShareAccess -Name "Shared Folder"
```

The configuration granted Full access to the built-in Administrators group and Change access to Domain Users.

NTFS permissions provided an additional layer of access control.

### SMB Access Verification

From the domain-joined Windows 11 client, the existing share was accessed using the server's short hostname:

```text
\\WIN-GM5BIN9RD76\Shared Folder
```

The same share was accessed using the server's fully qualified domain name:

```text
\\WIN-GM5BIN9RD76.turtle.local\Shared Folder
```

Both paths successfully opened the shared directory.

This confirmed that the Windows client could use the server's registered hostnames to access the SMB resource.

### Service Principal Name Inspection

To better understand how Active Directory identifies services for Kerberos authentication, the domain controller's registered computer names and Service Principal Names (SPNs) were inspected.

Commands used:

```cmd
netdom computername WIN-GM5BIN9RD76 /enumerate:ALLNAMES
setspn -L WIN-GM5BIN9RD76
```

### Kerberos Ticket Verification

After accessing the SMB share from the client, Kerberos tickets were inspected:

```cmd
klist
```

The client possessed a CIFS service ticket for:

```text
cifs/WIN-GM5BIN9RD76.turtle.local
```

The ticket used AES-256 encryption.

This provided evidence that the client obtained a Kerberos service ticket for the SMB service associated with the domain controller's registered hostname.

### SMB Alias Considerations

I also investigated whether the custom DNS alias `files.turtle.local` could be used to access the existing SMB share.

However, DNS alias resolution alone does not guarantee that a Windows file server will accept connections using an alternate hostname. Server identity, SMB configuration, and Kerberos service principal names must also be considered.

Because the target server was also the domain controller, I chose not to modify its alternate computer names or authentication configuration simply to enable the alias.

Instead, SMB access was verified using the domain controller's existing registered hostname.

**Outcome:** Verified DNS-based SMB connectivity and inspected the associated Kerberos service ticket without unnecessarily modifying domain controller identity settings.

A future exercise may explore custom SMB service names using a dedicated domain-joined member server.

---

## 7. Security and Administrative Considerations

Several security-related configuration details were reviewed throughout the project.

| Component | Configuration or Consideration |
|---|---|
| DNS Zone Updates | Secure dynamic updates |
| Zone Transfers | Disabled |
| DNS Infrastructure | Active Directory-integrated |
| Network | VMware NAT |
| SMB Authentication | CIFS Kerberos ticket verified |
| SMB Permissions | Share and NTFS permissions provide access controls |
| Custom SMB Aliases | Deferred to avoid unnecessary domain controller configuration changes |

These settings and decisions provided opportunities to examine how DNS administration intersects with access control, authentication, and infrastructure security.

DNS itself does not provide authorization to network resources. Successfully resolving a hostname does not guarantee that a client can connect to or authenticate to the associated service.

---

## 8. Key Skills Demonstrated

**Windows Server Administration**
- DNS Manager configuration and administration
- Active Directory-integrated zone management
- Forward and reverse lookup zone configuration
- DNS record creation and modification

**Network Troubleshooting**
- Forward and reverse name resolution
- DNS cache inspection and clearing
- TTL behavior
- DNS forwarder verification
- `nslookup` and PowerShell diagnostics

**Active Directory Integration**
- SRV record inspection
- Domain controller service discovery
- SMB hostname-based connectivity
- Kerberos ticket inspection
- Service Principal Name investigation

**Documentation and Analysis**
- Configuration verification
- Root cause identification
- Structured troubleshooting
- Technical documentation

---

## 9. Conclusion

This project provided practical experience managing DNS in a Windows Server 2022 Active Directory environment.

I configured and verified reverse DNS, managed custom resource records, investigated DNS caching discrepancies, and tested external name resolution through a configured forwarder.

The project also demonstrated DNS's importance to Active Directory service discovery and its relationship with SMB connectivity and Kerberos authentication.

One of the most valuable exercises involved troubleshooting a stale DNS client cache. Comparing authoritative DNS responses with locally cached records helped isolate the source of the discrepancy and verify the corrective action.

The SMB integration exercise also highlighted the importance of considering service identity and authentication requirements before modifying server configurations.

Together, these exercises strengthened my understanding of DNS as a core Windows Server infrastructure service and provided a foundation for future Active Directory administration and security-focused lab work.

## Future Improvements

Potential future exercises include:

- Configuring DNS for additional domain-joined servers.
- Investigating DNS replication in a multi-domain-controller environment.
- Exploring DNS auditing and diagnostic logging.
- Testing SMB aliases on a dedicated member server.
- Expanding Active Directory infrastructure management and troubleshooting.
