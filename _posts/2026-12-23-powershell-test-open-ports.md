---
title: "Testing Open Ports with PowerShell"
date: 2026-12-23
category: PowerShell
---

How to check whether a TCP port is open, using Windows PowerShell 5.1 or PowerShell 7.

Check which version you have with `$PSVersionTable.PSVersion`.

**Quick reference**

| Job | PowerShell 5.1 | PowerShell 7 |
| --- | --- | --- |
| Test a port | `Test-NetConnection` | `Test-Connection -TcpPort`, or `Test-NetConnection` on Windows |
| Set a timeout | Not built in | `-TimeoutSeconds` |
| Works on macOS and Linux | No | Yes, with `Test-Connection` |

**PowerShell 5.1**

```powershell
Test-NetConnection example.com -Port 443
```

Look for `TcpTestSucceeded : True`. For a plain true or false:

```powershell
Test-NetConnection example.com -Port 443 -InformationLevel Quiet
```

`tnc` is the short version, and common ports have names:

```powershell
tnc server01 -Port 3389
tnc server01 -CommonTCPPort RDP
tnc server01 -CommonTCPPort SMB
```

**PowerShell 7**

```powershell
Test-Connection example.com -TcpPort 443
Test-Connection example.com -TcpPort 443 -TimeoutSeconds 2
```

This gives you `True` or `False`. From version 7.4 you can see the response time too:

```powershell
Test-Connection example.com -TcpPort 443 -Detailed -Count 4
```

**Test several ports (works in both)**

`Test-NetConnection` is slow when a port is blocked, as you can't shorten the wait. This function does the same job with a one-second timeout:

```powershell
function Test-Port {
    param(
        [Parameter(Mandatory)][string[]]$ComputerName,
        [Parameter(Mandatory)][int[]]$Port,
        [int]$TimeoutMs = 1000
    )
    foreach ($computer in $ComputerName) {
        foreach ($p in $Port) {
            $client = New-Object System.Net.Sockets.TcpClient
            try { $open = $client.ConnectAsync($computer, $p).Wait($TimeoutMs) }
            catch { $open = $false }
            finally { $client.Close() }
            [pscustomobject]@{ Computer = $computer; Port = $p; Open = $open }
        }
    }
}

Test-Port -ComputerName server01, server02 -Port 80, 443, 3389
```

**What's listening on this PC?**

```powershell
Get-NetTCPConnection -State Listen |
    Sort-Object LocalPort |
    Select-Object LocalAddress, LocalPort, @{ n = 'Process'; e = { (Get-Process -Id $_.OwningProcess).Name } }
```

For one port:

```powershell
Get-NetTCPConnection -LocalPort 443 -State Listen
```

`127.0.0.1` means only this PC can connect. `0.0.0.0` or `::` means it's listening on every network.

**Common ports**

| Port | Used for |
| --- | --- |
| 22 | SSH and SFTP |
| 25 | Mail between servers |
| 53 | DNS |
| 80, 443 | Web |
| 389, 636 | LDAP, LDAPS |
| 445 | Windows file sharing |
| 587 | Sending mail from apps and devices |
| 993 | IMAP mail |
| 1433 | SQL Server |
| 3389 | Remote Desktop |
| 5985, 5986 | PowerShell remoting |
| 9100 | Network printing |

**If a port is closed**

1. Is the service running, and listening on the right address? Check on the server itself.
2. Does Windows Firewall on the server allow it?
3. Is there a firewall or VPN between the two?
4. Try from another PC on the same network as the server. If that works, the problem is in between.

**Good to know**

- These only test **TCP**. UDP doesn't confirm a connection, so test the service itself, such as `Resolve-DnsName` for DNS.
- An open port only shows that something answered. It doesn't mean the service is working properly.
- Many home and business internet links block outbound port 25, so a failed test there may not be the mail server's fault.
- Only scan networks you look after.

See also: [Ping, traceroute and network checks]({{ '/2026/12/powershell-ping-traceroute/' | relative_url }}), [DNS and email records in PowerShell]({{ '/2026/12/powershell-dns-email-records/' | relative_url }})
