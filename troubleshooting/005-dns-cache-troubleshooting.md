# Incident Report 005 — Stale DNS Client Cache Following an A Record Update

**Project:** Active Directory Home Lab  
**Environment:** Windows Server 2022 | Windows 11 Enterprise | VMware Workstation Pro  
**Domain:** Turtle.local  
**Incident Type:** DNS Resolution / Client-Side Caching  
**Severity:** Low — Controlled Lab Exercise  
**Status:** Resolved  
**Root Cause:** Confirmed — Unexpired cached DNS A record

---

## 1. Executive Summary

During a controlled DNS administration exercise, I simulated a server IP address change to investigate how DNS caching affects hostname resolution in a Windows Active Directory environment.

The authoritative DNS A record for `lab-fileserver.turtle.local` was changed from `192.168.41.160` to `192.168.41.170`.

After the change, direct DNS queries returned the updated address, while the Windows 11 client continued storing the previous address in its local DNS resolver cache.

I investigated the discrepancy using `nslookup`, `ipconfig`, and PowerShell.

The issue was resolved by clearing the Windows DNS client cache and performing a new hostname lookup.

**Outcome:** The Windows 11 client successfully resolved the hostname to the updated address.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | Windows Server 2022 |
| Client Workstation | Windows 11 Enterprise |
| Domain | Turtle.local |
| DNS Server | 192.168.41.142 |
| Client IP | 192.168.41.143 |
| Test Hostname | lab-fileserver.turtle.local |
| Original IP | 192.168.41.160 |
| Updated IP | 192.168.41.170 |
| DNS Record Type | Host (A) |
| Configured TTL | 1 hour |

The DNS zone was Active Directory-integrated and hosted on the Windows Server 2022 domain controller.

The simulated file server existed only as a DNS record. No physical or virtual machine was assigned its test IP addresses.

## 3. Scenario Description

To simulate a server migration, I modified the existing `lab-fileserver.turtle.local` A record in DNS Manager.

The IP address was changed from `192.168.41.160` to `192.168.41.170`, while the TTL remained set to one hour.

Before this modification, the Windows 11 workstation had resolved the hostname through Windows' normal hostname-resolution mechanism, causing the original address to be stored in its DNS client cache.

After modifying the authoritative DNS record, I compared the DNS server's response with the client-side cached information.

**Observed discrepancy:**

| Source | IP Address |
|---|---|
| Authoritative DNS server | 192.168.41.170 |
| Windows 11 DNS cache | 192.168.41.160 |

This represented a stale DNS cache scenario in which the client retained a previously valid answer after the authoritative record had changed.

## 4. Troubleshooting and Investigation

### Investigation 1 — Verify the DNS record configuration

**Objective:** Confirm that the A record had been updated on the DNS server.

I opened DNS Manager and inspected:

`Forward Lookup Zones → Turtle.local → lab-fileserver`

The record displayed the updated IPv4 address:

`192.168.41.170`

**Assessment:** The DNS record had been successfully modified.

### Investigation 2 — Query the DNS server directly

**Objective:** Determine whether the DNS server returned the updated address.

From the Windows 11 client, I executed:

```cmd
nslookup lab-fileserver.turtle.local 192.168.41.142
```

**Result:** The DNS server returned `192.168.41.170`.

**Assessment:** Direct DNS resolution was functioning correctly. The authoritative record contained the updated address.

### Investigation 3 — Inspect the Windows DNS client cache

**Objective:** Determine whether the workstation retained an outdated DNS response.

I executed:

```cmd
ipconfig /displaydns
```

The cache still contained:

```text
Record Name: lab-fileserver.turtle.local
Record Type: 1
A (Host) Record: 192.168.41.160
```

**Result:** The Windows 11 DNS client cache contained the previous address despite the DNS server returning the updated record.

**Assessment:** The discrepancy was associated with locally cached DNS information.

### Investigation 4 — Review DNS TTL behavior

**Objective:** Understand why the workstation retained the previous address.

The A record was configured with a Time to Live (TTL) of one hour.

During an earlier verification exercise, I used PowerShell to resolve the hostname:

```powershell
[System.Net.Dns]::GetHostAddresses("lab-fileserver.turtle.local")
```

I then inspected the cache using:

```cmd
ipconfig /displaydns
```

The record appeared with a remaining TTL of 3,572 seconds, slightly below its original 3,600-second lifetime.

This demonstrated that the Windows DNS client retained the response and counted down its remaining cache lifetime.

**Assessment:** The stale entry remained available because its cache lifetime had not yet expired.

## 5. Root Cause Analysis

The root cause was an **unexpired DNS A record stored in the Windows 11 client resolver cache**.

The authoritative DNS record had been updated, but the workstation retained the earlier response in accordance with its TTL.

This explains why:

- DNS Manager displayed the new IP address.
- Direct `nslookup` queries returned the new address.
- `ipconfig /displaydns` continued showing the old address.
- Clearing the cache allowed the client to obtain the updated record.

The discrepancy was caused by expected DNS caching behavior rather than an incorrectly configured authoritative DNS record.

## 6. Resolution

The following steps were performed on TestComp01:

1. Confirmed that the authoritative DNS server returned `192.168.41.170`.
2. Verified that the local resolver cache still contained `192.168.41.160`.
3. Cleared the Windows DNS resolver cache.
4. Performed a new hostname lookup.
5. Confirmed that the updated address was returned.

**Cache-clearing command:**

```cmd
ipconfig /flushdns
```

**Verification command:**

```powershell
[System.Net.Dns]::GetHostAddresses("lab-fileserver.turtle.local") |
    Select-Object IPAddressToString
```

**Result:**

```text
IPAddressToString
-----------------
192.168.41.170
```

**Outcome:** The Windows client successfully resolved the hostname to the current DNS address.

## 7. Lessons Learned

**DNS resolution and DNS caching are separate considerations.**

An authoritative DNS server can contain the correct record while a client continues using previously cached information.

**TTL influences how quickly DNS changes become visible.**

Longer TTL values reduce repeated DNS queries but can cause old information to remain cached after a record changes.

**Different diagnostic tools can reveal different information.**

`nslookup` typically queries the DNS server directly, whereas `ipconfig /displaydns` displays locally cached resolver information.

**Troubleshooting should isolate the source of a discrepancy.**

Comparing the authoritative DNS response with the local cache helped determine that the problem was client-side rather than an error in the server's DNS configuration.

**Corrective actions should be verified.**

Clearing the cache was followed by a new hostname lookup to confirm that Windows obtained the updated information.

## 8. Preventive Measures and Future Improvements

For future DNS-related changes, I plan to:

- Review TTL values before planned server migrations.
- Consider temporarily lowering TTLs ahead of planned DNS record changes when appropriate.
- Verify authoritative DNS records before clearing client caches.
- Use both direct DNS queries and Windows resolver tests when troubleshooting.
- Allow sufficient time for cached responses to expire when coordinating infrastructure changes.
- Document DNS modifications and their expected effects.

## 9. Conclusion

This controlled exercise demonstrated how DNS caching can cause a client to retain an outdated IP address after the authoritative DNS record has been modified.

By comparing direct DNS queries with locally cached records, I isolated the discrepancy to the Windows DNS client cache.

Clearing the cache and performing a new hostname lookup resolved the issue.

The exercise strengthened my understanding of DNS TTL behavior, Windows name resolution, and structured network troubleshooting.

---

**Skills Demonstrated:** Windows Server DNS · Active Directory · DNS Caching · TTL Analysis · nslookup · PowerShell · Root Cause Analysis · Network Troubleshooting
