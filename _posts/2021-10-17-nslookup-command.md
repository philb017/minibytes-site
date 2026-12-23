---
title: "NSLookup Command"
date: 2021-10-17
category: Utilities
---

`nslookup` asks a DNS server what it knows about a name. It's built into Windows, macOS and most Linux systems, so it's a quick first check when a website or email isn't working.

*Updated December 2026.*

**Basic use**

```powershell
nslookup minibytes.com.au
nslookup minibytes.com.au 9.9.9.9
nslookup 9.9.9.9
```

- The first line asks your normal DNS server.
- The second asks a specific one, in this case Quad9. Use whichever you like, such as `1.1.1.1` (Cloudflare) or `8.8.8.8` (Google).
- The third looks up the name for an IP address.

**Look up a record type**

```powershell
nslookup -type=a minibytes.com.au 9.9.9.9
nslookup -type=aaaa minibytes.com.au 9.9.9.9
nslookup -type=cname www.minibytes.com.au 9.9.9.9
nslookup -type=mx minibytes.com.au 9.9.9.9
nslookup -type=txt minibytes.com.au 9.9.9.9
nslookup -type=ns minibytes.com.au 9.9.9.9
nslookup -type=soa minibytes.com.au 9.9.9.9
```

| Type | Shows |
| --- | --- |
| `A` | IPv4 address |
| `AAAA` | IPv6 address |
| `CNAME` | The name this one points to |
| `MX` | Mail servers. The lowest number is tried first |
| `TXT` | Text records, such as SPF and domain verification |
| `NS` | The domain's name servers |
| `SOA` | Primary name server, serial number and timers |
| `PTR` | The name for an IP address |
| `SRV` | Where to find a service, such as a domain controller |

Don't rely on `-type=any`. Many DNS servers now give a partial answer or refuse it, so look up each type you need.

**Email records**

```powershell
nslookup -type=mx example.com
nslookup -type=txt example.com
nslookup -type=txt _dmarc.example.com
nslookup -type=txt selector1._domainkey.example.com
```

These are the mail servers, SPF, DMARC and DKIM. The DKIM selector depends on the mail provider. Microsoft 365 uses `selector1` and `selector2`.

**Find a domain controller**

```powershell
nslookup -type=srv _ldap._tcp.dc._msdcs.corp.example.com
```

**Has my DNS change worked yet?**

Find the domain's own name servers, then ask one of them directly:

```powershell
nslookup -type=ns example.com
nslookup www.example.com ns1.example.com
```

- **Right there, but wrong elsewhere:** the change is fine. Other servers are still using a saved copy, so wait for the TTL to run out.
- **Wrong there too:** the change wasn't saved, or it was made at the wrong DNS host.

To see the TTL, use `-debug`:

```powershell
nslookup -debug www.example.com
```

If only your PC has the old answer, clear its cache:

```powershell
ipconfig /flushdns
```

**What the answers mean**

| Message | Meaning |
| --- | --- |
| `Non-authoritative answer` | Normal. The answer came from a server's saved copy, not the domain's own name server |
| `Non-existent domain` | The name doesn't exist. Check the spelling |
| `No answer`, or only the SOA details | The name exists, but it doesn't have that record type |
| `Query refused` | That server won't answer you for this domain |
| `DNS request timed out` | Can't reach the DNS server. Check the network, or whether a firewall blocks port 53 |

**Good to know**

- `nslookup` asks the DNS server directly. It skips the PC's hosts file and DNS cache, so it can give a different answer to your browser.
- If Windows adds your company's domain to the end of a name, put a dot after it: `nslookup example.com.`

Reference: [nslookup (Microsoft docs)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup)

See also: [DNS and email records in PowerShell]({{ '/2026/12/powershell-dns-email-records/' | relative_url }}), [Ping, traceroute and network checks]({{ '/2026/12/powershell-ping-traceroute/' | relative_url }}), [Domain Management Websites]({{ '/2021/10/domain-management-websites/' | relative_url }})
