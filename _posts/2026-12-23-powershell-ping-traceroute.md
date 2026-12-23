---
title: "Ping, Traceroute and Network Checks in PowerShell"
date: 2026-12-23
category: PowerShell
---

The everyday commands for working out why something won't connect.

**Where to start**

Work outwards and stop at the first one that fails:

```powershell
Get-NetIPConfiguration                        # 1. Do I have an address, gateway and DNS server?
Test-Connection 192.168.1.1 -Count 2          # 2. Can I reach the gateway? Use yours from step 1
Test-Connection 1.1.1.1 -Count 2              # 3. Can I reach the internet?
Resolve-DnsName example.com                   # 4. Does DNS work?
Test-NetConnection example.com -Port 443      # 5. Can I reach the service?
```

If step 3 works but step 4 doesn't, it's DNS. An address starting with `169.254` in step 1 means the PC didn't get one from DHCP.

**Ping**

```powershell
ping example.com
ping -t example.com
Test-Connection example.com -Count 4
Test-Connection example.com -Count 2 -Quiet
```

`ping -t` keeps going until you press Ctrl+C. `-Quiet` gives you true or false, which is handy in scripts.

`Test-Connection` works in both versions of PowerShell, but there are some differences:

| | PowerShell 5.1 | PowerShell 7 |
| --- | --- | --- |
| Response time is called | `ResponseTime` | `Latency` |
| Keep pinging | Not available, use `ping -t` | `-Repeat` |
| Set a timeout | Not available | `-TimeoutSeconds 1` |

**Traceroute**

Shows each router on the way, so you can see where it slows down or stops:

```powershell
tracert -d example.com
Test-NetConnection example.com -TraceRoute
```

`-d` skips the name lookups, which makes it much faster. In PowerShell 7 you can also use:

```powershell
Test-Connection example.com -Traceroute
```

To check for packet loss along the way, use `pathping`. It takes a few minutes:

```powershell
pathping -n example.com
```

**Reading a traceroute**

- `* * *` in the middle is usually fine. Many routers don't reply to traceroute.
- `* * *` all the way to the end means it's blocked or down after the last router that replied. The destination may also just ignore pings.
- One slow hop doesn't matter if the ones after it are fast. If everything after it is slow too, that's where the problem starts.

**Your network settings**

```powershell
Get-NetIPConfiguration
Get-NetAdapter
Get-DnsClientServerAddress -AddressFamily IPv4
Get-NetConnectionProfile
ipconfig /all
```

`Get-NetAdapter` shows the link speed. A PC stuck at 100 Mbps often has a bad cable.

**Public IP address**

```powershell
Invoke-RestMethod https://api.ipify.org
```

**Which way will traffic go?**

```powershell
Find-NetRoute -RemoteIPAddress 10.0.0.10
Get-NetRoute -DestinationPrefix 0.0.0.0/0
```

This is useful with a VPN connected, to check whether traffic is going through it.

**Devices on the local network**

```powershell
Get-NetNeighbor -AddressFamily IPv4 -State Reachable, Stale
```

To see what answers a ping on your subnet, in PowerShell 7:

```powershell
1..254 | ForEach-Object -Parallel {
    $ip = "192.168.1.$_"
    if (Test-Connection $ip -Count 1 -TimeoutSeconds 1 -Quiet) { $ip }
} -ThrottleLimit 50 | Sort-Object { [version]$_ }
```

**VPN or large files not working? Check the MTU**

```powershell
ping -f -l 1472 example.com
```

`Packet needs to be fragmented` means the packets are too big for the link. Lower 1472 until it works, then add 28 to get the MTU. PowerShell 7 can work it out for you:

```powershell
Test-Connection example.com -MtuSize
```

**Wi-Fi signal**

```powershell
netsh wlan show interfaces
```

**Quick fixes**

```powershell
Clear-DnsClientCache
ipconfig /release; ipconfig /renew
Restart-NetAdapter -Name "Ethernet"
```

The last two disconnect you for a moment, so don't run them over a remote session. `Restart-NetAdapter` needs an administrator window.

If the network is still broken, reset it and restart the PC. This clears any fixed IP address, so write it down first:

```powershell
netsh winsock reset
netsh int ip reset
```

**Good to know**

A failed ping doesn't prove something is down, because many servers and firewalls block it. Test the port as well.

See also: [Testing open ports]({{ '/2026/12/powershell-test-open-ports/' | relative_url }}), [DNS and email records in PowerShell]({{ '/2026/12/powershell-dns-email-records/' | relative_url }}), [NSLookup Command]({{ '/2021/10/nslookup-command/' | relative_url }})
