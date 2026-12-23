---
title: "MikroTik firewall rules for a network with VLANs"
date: 2026-12-23
category: MikroTik
description: "A RouterOS v7 firewall that keeps guest, IoT and lab networks internet-only, for IPv4 and IPv6."
---

This RouterOS v7 ruleset gives guest, IoT and lab networks internet access and nothing else. The main LAN can still reach everything.

If you haven't set up the VLANs yet, start with [MikroTik VLAN filtering without locking yourself out](/2026/12/mikrotik-vlan-filtering/).

## The network

Addresses and VLAN IDs here are examples. Swap in your own.

| Network | Interface | Subnet | Can reach |
| --- | --- | --- | --- |
| Main LAN | `bridge` | 192.168.10.0/24 | Everything |
| IoT | `vlan50-iot` | 192.168.50.0/24 | Internet |
| Guest | `vlan70-guest` | 192.168.70.0/24 | Internet |
| Lab | `vlan80-lab` | 192.168.80.0/24 | Internet |

## How the rules are read

- **`input`** is traffic to the router itself. **`forward`** is traffic passing through it.
- Rules run top to bottom, and the first accept, drop or reject wins.
- Anything that [matches no rule is accepted](https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/filter), so each chain needs its own drops.

Take a backup, then press Ctrl+X for Safe Mode. If a rule cuts you off, the router undoes the changes. Press Ctrl+X again to keep them.

```
/export file=before-firewall
```

## Interface lists

Write rules against lists, not interfaces. A new network then only needs a list entry. Skip the `WAN` and `LAN` lines if your router already has those lists.

```
/interface list
add name=WAN
add name=LAN
add name=IOT
add name=GUEST
add name=LAB

/interface list member
add list=WAN interface=ether1
add list=LAN interface=bridge
add list=IOT interface=vlan50-iot
add list=GUEST interface=vlan70-guest
add list=LAB interface=vlan80-lab
```

Keep the isolated VLANs out of `LAN`. Anything in that list gets full access to the router.

## Bogons

These source addresses should never arrive from the internet:

```
/ip firewall address-list
add list=bogons address=0.0.0.0/8
add list=bogons address=10.0.0.0/8
add list=bogons address=127.0.0.0/8
add list=bogons address=169.254.0.0/16
add list=bogons address=172.16.0.0/12
add list=bogons address=192.0.2.0/24
add list=bogons address=192.168.0.0/16
add list=bogons address=198.51.100.0/24
add list=bogons address=203.0.113.0/24
add list=bogons address=224.0.0.0/4
add list=bogons address=240.0.0.0/4
```

**Behind CGNAT?** Many published lists include `100.64.0.0/10`. If your WAN address is in that range, leave it out or you'll drop traffic from your ISP's gateway. Likewise, if the router sits behind another router, remove the range that one uses.

## Input chain: protect the router

This replaces your existing input rules, so add any extras you rely on, such as a VPN port. The router is unprotected between the `remove` and the last `add`, so paste it as one block.

```
/ip firewall filter
remove [find chain=input dynamic=no]
add chain=input action=accept connection-state=established,related,untracked comment="in: established"
add chain=input action=drop connection-state=invalid comment="in: drop invalid"
add chain=input action=accept in-interface-list=WAN protocol=udp src-port=67 dst-port=68 comment="in: ISP DHCP"
add chain=input action=drop in-interface-list=WAN src-address-list=bogons comment="in: drop bogons"
add chain=input action=accept protocol=icmp comment="in: ICMP"
add chain=input action=accept in-interface-list=GUEST protocol=udp dst-port=67,123 comment="guest: dhcp/ntp"
add chain=input action=accept in-interface-list=LAB protocol=udp dst-port=67,123 comment="lab: dhcp/ntp"
add chain=input action=accept in-interface-list=IOT protocol=udp dst-port=53,67,123 comment="iot: dns/dhcp/ntp"
add chain=input action=accept in-interface-list=IOT protocol=tcp dst-port=53 comment="iot: dns tcp"
add chain=input action=drop in-interface-list=!LAN comment="in: drop all not from LAN"
```

The ISP DHCP rule sits above the bogon drop because some ISPs run DHCP from a private address.

Guest and lab can't use the router for DNS, so they can't look up your internal names. Give them a public resolver through DHCP instead. This one filters malware and adult content:

```
/ip dhcp-server network
set [find address=192.168.70.0/24] dns-server=1.1.1.3,1.0.0.3
set [find address=192.168.80.0/24] dns-server=1.1.1.3,1.0.0.3
```

## Forward chain: isolate the VLANs

Each isolated network gets a pair of rules: allow it out to the WAN, then block everything else.

```
/ip firewall filter
remove [find chain=forward dynamic=no]
add chain=forward action=accept connection-state=established,related,untracked comment="fwd: established"
add chain=forward action=drop connection-state=invalid comment="fwd: drop invalid"
add chain=forward action=drop in-interface-list=WAN src-address-list=bogons comment="fwd: drop bogons"
add chain=forward action=drop src-mac-address=00:00:5E:00:53:01 out-interface-list=WAN comment="block camera internet"
add chain=forward action=accept in-interface-list=GUEST out-interface-list=WAN comment="guest: internet only"
add chain=forward action=drop in-interface-list=GUEST comment="guest: drop all else"
add chain=forward action=accept in-interface-list=IOT out-interface-list=WAN comment="iot: internet only"
add chain=forward action=reject reject-with=icmp-admin-prohibited in-interface-list=IOT comment="iot: reject all else"
add chain=forward action=accept in-interface-list=LAB out-interface-list=WAN comment="lab: internet only"
add chain=forward action=reject reject-with=icmp-admin-prohibited in-interface-list=LAB comment="lab: reject all else"
add chain=forward action=drop connection-state=new connection-nat-state=!dstnat in-interface-list=WAN comment="fwd: drop WAN not port-forwarded"
```

- **LAN to IoT still works.** The first rule lets replies back, so a phone on the main LAN can control a light. The light can't start a connection to the phone.
- **The MAC rule** is for a device that should never reach the internet. Use its real MAC, or delete the line. It only works for devices directly on one of the router's own networks.
- **Reject or drop?** Reject fails straight away, which makes your own networks easier to troubleshoot. Drop tells guests and the internet nothing.
- **There's no FastTrack rule**, because I use [CAKE](/2026/12/mikrotik-cake-bufferbloat/) and FastTrack bypasses it. If you don't shape traffic, add FastTrack *above* the first accept. Below it, the accept matches first and FastTrack never fires.

### Stricter: block by default

With the rules above, a VLAN you add later can reach everything until you write rules for it. To close that gap, allow what you want and drop the rest:

```
/ip firewall filter
add chain=forward action=accept in-interface-list=LAN comment="lan: allow all"
add chain=forward action=accept connection-nat-state=dstnat in-interface-list=WAN comment="fwd: port forwards"
add chain=forward action=drop comment="fwd: drop everything else"
```

## Force IoT DNS and NTP through the router

Plenty of IoT devices ignore DHCP and use a hard-coded DNS server. These rules redirect them:

```
/ip firewall nat
add chain=dstnat action=redirect protocol=udp dst-port=53 in-interface-list=IOT comment="iot: force DNS"
add chain=dstnat action=redirect protocol=tcp dst-port=53 in-interface-list=IOT comment="iot: force DNS tcp"
add chain=dstnat action=redirect protocol=udp dst-port=123 in-interface-list=IOT comment="iot: force NTP"
```

The router has to answer both. Check that `allow-remote-requests` is on in `/ip dns print` and that `/system ntp server print` shows it enabled. This doesn't catch DNS over HTTPS.

## IPv6 needs its own rules

None of the rules above apply to IPv6. Without a separate ruleset, devices with a public IPv6 address can be reached directly from the internet.

```
/ipv6 firewall filter
remove [find dynamic=no]
add chain=input action=accept connection-state=established,related,untracked comment="in6: established"
add chain=input action=drop connection-state=invalid comment="in6: drop invalid"
add chain=input action=accept protocol=icmpv6 comment="in6: ICMPv6"
add chain=input action=accept protocol=udp dst-port=546 src-address=fe80::/10 comment="in6: DHCPv6-PD"
add chain=input action=drop in-interface-list=!LAN comment="in6: drop all not from LAN"
add chain=forward action=accept connection-state=established,related,untracked comment="fwd6: established"
add chain=forward action=drop connection-state=invalid comment="fwd6: drop invalid"
add chain=forward action=drop src-mac-address=00:00:5E:00:53:01 out-interface-list=WAN comment="block camera internet v6"
add chain=forward action=drop protocol=icmpv6 hop-limit=equal:1 comment="fwd6: drop hop-limit 1"
add chain=forward action=accept protocol=icmpv6 comment="fwd6: ICMPv6"
add chain=forward action=drop in-interface-list=!LAN comment="fwd6: drop all not from LAN"
```

Don't block ICMPv6 outright, because IPv6 depends on it. Here only the main LAN has IPv6. If you hand it to the other VLANs, each one needs an internet-only accept above the last rule.

## Lock down management

MAC WinBox works at layer 2, so IP firewall rules don't stop it. Limit it to the main LAN and turn off the services you don't use:

```
/tool mac-server set allowed-interface-list=LAN
/tool mac-server mac-winbox set allowed-interface-list=LAN
/ip service disable telnet,ftp,www,api,api-ssl
/ip upnp set enabled=no
```

This turns off WebFig too, so make sure WinBox or SSH works first.

## Test it

1. Join the guest Wi-Fi with a phone. It should get a 192.168.70.x address and load websites.
2. Try to open something on the main LAN, then the router's own address. Both should fail.
3. Repeat on the other VLANs.
4. With Wi-Fi off, try a LAN device's public IPv6 address over mobile data. It should time out. This only counts if your carrier gives the phone IPv6.
5. Check that the counters moved on the rules you expected.

```
/ip firewall filter print stats
/ipv6 firewall filter print stats
```

If a VLAN has an address but no internet, look at its two forward counters. If the block rule is climbing and the accept isn't, check the members of your interface lists.

## Mistakes that cost me time

**`remove [find chain=forward]` failed and left the old rules in place.** RouterOS can add a dynamic dummy rule for FastTrack counters. It can't be removed, so the whole command failed. My new rules landed underneath the old ones and did nothing. Adding `dynamic=no` avoids it.

**Guest had an address but no DNS.** DHCP was handing out a DNS server on the main LAN, which the isolation rules correctly blocked.

**New rules go to the bottom of the list.** That puts them below the drops. Place them by comment instead:

```
/ip firewall filter add chain=input action=accept in-interface-list=IOT protocol=udp dst-port=5353 comment="iot: mdns" place-before=[find comment="in: drop all not from LAN"]
```
