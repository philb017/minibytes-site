---
title: "MikroTik VLAN filtering without locking yourself out"
date: 2026-12-23
category: MikroTik
description: "Set up bridge VLAN filtering on RouterOS v7 in a safe order, including the bridge PVID that's easy to miss."
---

If your session drops the moment you turn on `vlan-filtering`, check the PVID on the bridge itself. Setting it on the port alone isn't enough.

## The layout

One cable runs from the router to a managed switch. The main LAN is untagged on it, and the other networks are tagged. VLAN IDs and subnets are examples.

| VLAN | Network | Subnet | On the trunk |
| --- | --- | --- | --- |
| 10 | Main LAN | 192.168.10.0/24 | Untagged |
| 50 | IoT | 192.168.50.0/24 | Tagged |
| 70 | Guest | 192.168.70.0/24 | Tagged |

The WAN is `ether1`, the switch is on `ether2`, and the main LAN's address is already on `bridge`.

Set the switch port to match first: VLAN 10 untagged (native), 50 and 70 tagged. Do the same on the ports feeding your access points.

## 1. Back up and turn on Safe Mode

```
/export file=before-vlans
```

Press Ctrl+X in the terminal. If you lose the session, the router undoes everything since that point.

## 2. Create the VLANs

None of this affects the main LAN yet. Repeat the block for guest, using VLAN 70.

```
/interface vlan add name=vlan50-iot vlan-id=50 interface=bridge
/ip address add address=192.168.50.1/24 interface=vlan50-iot
/ip pool add name=pool-iot ranges=192.168.50.100-192.168.50.250
/ip dhcp-server add name=dhcp-iot interface=vlan50-iot address-pool=pool-iot disabled=no
/ip dhcp-server network add address=192.168.50.0/24 gateway=192.168.50.1 dns-server=192.168.50.1
```

For guest, use a public DNS server if your firewall stops guests reaching the router's own.

## 3. Fill in the bridge VLAN table

```
/interface bridge vlan
add bridge=bridge vlan-ids=10 untagged=bridge,ether2
add bridge=bridge vlan-ids=50 tagged=bridge,ether2
add bridge=bridge vlan-ids=70 tagged=bridge,ether2
```

The bridge is listed as a member because it's also the router's own connection to each VLAN. Recent v7 releases add it to the tagged VLANs automatically, but listing it does no harm.

## 4. Set the PVID in both places

The PVID decides which VLAN untagged traffic belongs to. The port needs it, and **so does the bridge**:

```
/interface bridge port set [find interface=ether2] pvid=10
/interface bridge set bridge pvid=10
```

The second line is the one I missed. The bridge's PVID defaults to 1, so the router was talking on VLAN 1 while the LAN was on VLAN 10. My session dropped every time I turned filtering on, and it took six attempts to find out why.

If other router ports carry the main LAN, set their PVID to 10 as well, or they'll be stranded on VLAN 1.

## 5. Check, then turn on filtering

```
/interface bridge print detail
/interface bridge port print
/interface bridge vlan print
```

Before you go on, confirm that:

- the bridge shows `pvid=10`
- `ether2` shows PVID 10
- VLAN 10 lists `bridge` and `ether2` as untagged
- VLANs 50 and 70 list `ether2` as tagged

Then turn it on:

```
/interface bridge set bridge vlan-filtering=yes
```

If the session is still up after a few seconds, press Ctrl+X again to keep the changes. If it dropped, wait for Safe Mode to undo it and recheck the PVIDs.

## 6. Test each network

Connect a device to each VLAN and check that it gets an address in the right subnet:

```
/ip dhcp-server lease print
```

**The VLANs aren't isolated yet.** The router will happily route between them until the firewall says otherwise, so add the [firewall rules](/2026/12/mikrotik-firewall-rules-vlans/) before letting guests on.

## If something's wrong

| Symptom | Check |
| --- | --- |
| Session drops when filtering turns on | PVID on the bridge itself |
| No DHCP address on a VLAN | VLAN tagged on the switch port, the access point port and `ether2` |
| Device gets a main LAN address instead | Wi-Fi network or switch port not assigned to the VLAN |
| Address but no websites | DNS server the VLAN is given, and whether the firewall lets it through |
| Address but no internet at all | The VLAN's accept rule to the WAN, and the masquerade rule |
| Traffic between ports gets slower | `/interface bridge port print` for the `H` flag. Some switch chips lose hardware offload with VLAN filtering on. |
