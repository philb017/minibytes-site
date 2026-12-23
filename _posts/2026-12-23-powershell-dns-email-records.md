---
title: "Checking DNS and Email Records with PowerShell"
date: 2026-12-23
category: PowerShell
---

`Resolve-DnsName` is PowerShell's version of `nslookup`. It works in Windows PowerShell 5.1 and in PowerShell 7 on Windows.

**Basic use**

```powershell
Resolve-DnsName example.com
Resolve-DnsName example.com -Type MX
Resolve-DnsName example.com -Type MX -Server 1.1.1.1
Resolve-DnsName 1.1.1.1
```

Use `-Server` to ask a particular DNS server. The last line looks up the name for an IP address.

**DNS record types**

| Type | What it does | Example |
| --- | --- | --- |
| `A` | Points a name to an IPv4 address | `Resolve-DnsName example.com -Type A` |
| `AAAA` | Points a name to an IPv6 address | `Resolve-DnsName example.com -Type AAAA` |
| `CNAME` | Points a name to another name | `Resolve-DnsName www.example.com -Type CNAME` |
| `MX` | Where to deliver email | `Resolve-DnsName example.com -Type MX` |
| `TXT` | Text, such as SPF and domain verification | `Resolve-DnsName example.com -Type TXT` |
| `NS` | The domain's name servers | `Resolve-DnsName example.com -Type NS` |
| `SOA` | Primary name server, serial number and timers | `Resolve-DnsName example.com -Type SOA` |
| `PTR` | Points an IP address back to a name | `Resolve-DnsName 1.1.1.1 -Type PTR` |
| `SRV` | Where to find a service | `Resolve-DnsName _ldap._tcp.dc._msdcs.corp.example.com -Type SRV` |
| `CAA` | Who can issue certificates for the domain | See below |

If you get an `SOA` record back when you asked for something else, that record type doesn't exist for that name.

`Resolve-DnsName` can't look up `CAA`, so ask Google's DNS over the web:

```powershell
(Invoke-RestMethod "https://dns.google/resolve?name=example.com&type=CAA").Answer
```

**Email records**

| Record | Where it lives | What it does |
| --- | --- | --- |
| MX | `example.com` | Lists the servers that receive mail |
| SPF | TXT on `example.com` | Lists who can send mail for the domain |
| DKIM | `<selector>._domainkey.example.com` | The key used to check a message's signature |
| DMARC | TXT on `_dmarc.example.com` | What to do with mail that fails SPF and DKIM |
| MTA-STS | TXT on `_mta-sts.example.com` | Asks other servers to use encryption when they send to you |
| TLS-RPT | TXT on `_smtp._tls.example.com` | Where to send reports about failed encryption |
| Autodiscover | CNAME on `autodiscover.example.com` | Helps Outlook find the mailbox |

MX, SPF, DKIM and DMARC matter most. The rest are optional.

**MX**

```powershell
Resolve-DnsName example.com -Type MX | Sort-Object Preference | Select-Object NameExchange, Preference
```

The lowest preference is tried first.

**SPF**

```powershell
Resolve-DnsName example.com -Type TXT | Where-Object { $_.Strings -match '^v=spf1' } | ForEach-Object { $_.Strings -join '' }
```

- You should only have **one** SPF record. Two will make SPF fail.
- It can't need more than 10 DNS lookups. Each `include` counts, and so do the ones inside it.
- `-all` means reject anything not listed. `~all` means treat it as suspicious.

**DKIM**

You need to know the selector, which depends on the mail provider. Microsoft 365 uses these two:

```powershell
Resolve-DnsName selector1._domainkey.example.com -Type CNAME
Resolve-DnsName selector2._domainkey.example.com -Type CNAME
```

Google Workspace normally uses `google`, as a TXT record:

```powershell
Resolve-DnsName google._domainkey.example.com -Type TXT
```

For anything else, open the headers of a message they've sent and look for `s=` in the `DKIM-Signature` line.

**DMARC**

```powershell
(Resolve-DnsName _dmarc.example.com -Type TXT).Strings
```

| Policy | What happens to mail that fails |
| --- | --- |
| `p=none` | Nothing, it's only reported |
| `p=quarantine` | Goes to junk |
| `p=reject` | Blocked |

Start with `none`, read the reports, then tighten it once all your real mail passes.

**Check a domain's email setup in one go**

```powershell
function Get-MailRecord {
    param(
        [Parameter(Mandatory)][string]$Domain,
        [string[]]$Selector = @('selector1', 'selector2', 'google'),
        [string]$Server = '1.1.1.1'
    )

    $find = {
        param($Name, $Type)
        Resolve-DnsName $Name -Type $Type -Server $Server -DnsOnly -ErrorAction SilentlyContinue
    }
    $text = {
        param($Name, $Match)
        & $find $Name TXT | Where-Object { $_.Strings } |
            ForEach-Object { $_.Strings -join '' } | Where-Object { $_ -match $Match }
    }

    $dkim = foreach ($s in $Selector) {
        if (& $text "$s._domainkey.$Domain" 'p=') { $s }
    }

    [pscustomobject]@{
        Domain = $Domain
        MX     = (& $find $Domain MX | Where-Object NameExchange | Sort-Object Preference).NameExchange -join ', '
        SPF    = (& $text $Domain '^v=spf1') -join ' | '
        DKIM   = $dkim -join ', '
        DMARC  = (& $text "_dmarc.$Domain" '^v=DMARC1') -join ' | '
    }
}

Get-MailRecord example.com
```

A blank means it wasn't found. For DKIM, it may just be using a different selector:

```powershell
Get-MailRecord example.com -Selector s1, s2, k1
```

For a list of domains:

```powershell
'example.com', 'example.net' | ForEach-Object { Get-MailRecord $_ } | Export-Csv C:\Temp\mail-records.csv -NoTypeInformation
```

**Domains that don't send email**

Protect these too, or someone can send mail pretending to be you. Add these records:

| Name | Type | Value |
| --- | --- | --- |
| `example.com` | TXT | `v=spf1 -all` |
| `_dmarc.example.com` | TXT | `v=DMARC1; p=reject;` |

**Has my DNS change worked yet?**

Compare the answer from a few public servers:

```powershell
foreach ($server in '1.1.1.1', '8.8.8.8', '9.9.9.9') {
    Resolve-DnsName www.example.com -Type A -Server $server -DnsOnly |
        Select-Object @{ n = 'Server'; e = { $server } }, Name, IPAddress, TTL
}
```

Then ask one of the domain's own name servers, which always has the latest version:

```powershell
$ns = (Resolve-DnsName example.com -Type NS | Where-Object NameHost)[0].NameHost
Resolve-DnsName www.example.com -Server $ns
```

If that's right but the others aren't, wait for the `TTL` to run out. It's in seconds. Lower the TTL a day before a planned change and the switch will be quicker.

To clear your own PC's saved answers:

```powershell
Clear-DnsClientCache
```

See also: [NSLookup Command]({{ '/2021/10/nslookup-command/' | relative_url }}), [Testing open ports]({{ '/2026/12/powershell-test-open-ports/' | relative_url }}), [Domain Management Websites]({{ '/2021/10/domain-management-websites/' | relative_url }})
