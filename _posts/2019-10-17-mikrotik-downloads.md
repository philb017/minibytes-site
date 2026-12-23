---
title: "MikroTik Downloads"
date: 2019-10-17
category: MikroTik
---

Where to get WinBox, RouterOS and Netinstall, and how to upgrade a MikroTik that has no internet access.

*Updated December 2026 for RouterOS 7 and WinBox 4.*

## Download links

- [RouterOS, WinBox, Netinstall and SwOS](https://mikrotik.com/download)
- [Changelogs](https://mikrotik.com/download/changelogs) (read these before you upgrade)
- [Security notices](https://mikrotik.com/supportsec)
- [Documentation](https://manual.mikrotik.com/) (this replaces the old wiki and help sites)

Only download from mikrotik.com. Copycat WinBox sites turn up in search results.

## WinBox

WinBox is the desktop app for managing RouterOS. Version 4 runs natively on Windows, macOS and Linux, so you don't need Wine any more.

**Install**

- **Windows and Linux:** extract the ZIP into its own folder with nothing else in it. Its self-update needs that. Then run `WinBox.exe`, or `./WinBox` on Linux.
- **macOS:** open the DMG and drag WinBox to Applications.

**Connect**

1. Open the **Neighbors** tab to see the MikroTik devices on your local network.
2. Click the **IP address** to connect normally. Click the **MAC address** if the router has no IP or you can't reach it.
3. Log in as `admin`. On newer devices the password is on the sticker. Older ones have none, so set one straight away.

Use the IP address when you can, as MAC connections are less reliable.

**If it won't connect**

- WinBox uses TCP port 8291. Check that the router's firewall and your PC's firewall allow it.
- On Windows, MAC connections can fail if file and printer sharing is turned off.
- If no neighbours show up, plug straight into the router and turn off Wi-Fi and any VPN.

**Keep it secure**

Never open WinBox to the internet. Limit it to your LAN, and use a VPN from outside:

```
/ip service set winbox available-from=192.168.88.0/24
/tool mac-server mac-winbox set allowed-interface-list=LAN
```

Some older versions call the first setting `address` instead of `available-from`. If you save passwords in WinBox, use **Set file password** to encrypt them.

## Find out what you need

Run this on the router before you download anything:

```
/system resource print
/system package print
/system routerboard print
```

Write down:

- **`architecture-name`**, such as `arm`, `arm64`, `mipsbe` or `mmips`. The download has to match it.
- **Every package that's installed.** You need the new version of each one.
- **`free-hdd-space`**. Small 16 MB devices can run out of room.

**Which channel?**

| Channel | Use it for |
| --- | --- |
| Long-term | Critical fixes only. Best where you want the fewest changes |
| Stable | Most routers |
| Testing and development | Lab use only |

## Back up first

```
/system backup save name=before-upgrade password="<password>"
/export show-sensitive file=before-upgrade
```

Copy both files off the router. The `.backup` file restores the same router. The `.rsc` file is readable text you can use to rebuild on different hardware. **It includes your passwords and keys,** so store it safely, or leave out `show-sensitive`.

## Offline RouterOS upgrade

Use this when the router can't reach the internet, or you want to choose the exact version.

**1. Download the files on your PC**

- The main **RouterOS** package for your architecture
- The **Extra packages** archive for the same architecture and version, if `/system package print` listed anything besides `routeros`

Extract the archive and pick out only the packages you already have installed.

**Don't forget the Wi-Fi package.** In RouterOS 7, Wi-Fi drivers are separate from the main package. If you leave yours out, Wi-Fi may not work after the upgrade:

| Package | For |
| --- | --- |
| `wifi-qcom` | Wi-Fi 6 devices |
| `wifi-qcom-be` | Wi-Fi 7 devices |
| `wifi-qcom-ac` | Some Wi-Fi 5 devices, instead of `wireless` |
| `wireless` | Older devices |

**2. Upload them**

In WinBox, open **Files** and drag the `.npk` files into the top level, not into a folder. If SSH is on, you can use `scp` instead:

```
scp routeros-<version>-<arch>.npk admin@192.168.88.1:/
```

Check that they're all there and the sizes match:

```
/file print where type=package
```

**3. Reboot**

```
/system reboot
```

The router installs the packages as it starts. **Don't cut the power.** It can take a few minutes.

**4. Check it worked**

```
/system package print
/log print
```

If the version hasn't changed, look in the log. The usual causes are the wrong architecture, a missing package, versions that don't match, or not enough space.

## Upgrade the RouterBOOT firmware

This is the bootloader, and it's separate from RouterOS. The new version comes with the RouterOS package, so there's nothing else to download. Do it after each RouterOS upgrade:

```
/system routerboard print
/system routerboard upgrade
/system reboot
```

After the reboot, `current-firmware` should match `upgrade-firmware`. To have it done for you after future upgrades:

```
/system routerboard settings set auto-upgrade=yes
```

It still takes a second reboot to apply.

## Upgrade several routers from one local copy

One router can hand out packages to the others, so only one needs the files. Upload the packages for every architecture you use to the main router, then add a limited user for it:

```
/user group add name=package-source policy=read,winbox,ftp
/user add name=packages group=package-source password="<password>"
```

On each of the other routers:

```
/system package local-update update-package-source add address=192.168.88.1 user=packages password="<password>"
/system package local-update refresh
/system package local-update print
/system package local-update download-all reboot-after-download=yes
```

The last line **reboots the router** once it has the files.

## Upgrading from RouterOS 6

Get to the latest 6.49 release first, then move to version 7. Routing, especially BGP and OSPF, changed a lot, so read MikroTik's upgrade notes and check those settings afterwards. Try it on a spare router first if you can.

## Going back a version

Upload the older packages the same way, then run this instead of a normal reboot:

```
/system package downgrade
```

Don't go below the version in `factory-software`, shown by `/system resource print`. Newer settings may not survive, so have your backup from the older version ready.

## Netinstall: when it won't boot

Netinstall reinstalls RouterOS over the network cable. It **wipes the router**, including its files. It can try to save the config first, but don't count on it.

1. Download Netinstall and the RouterOS package for your architecture. Add the Wi-Fi package if you need it.
2. Give your PC a fixed address, such as `192.168.88.2/24`. Turn off Wi-Fi, other network adapters and the firewall.
3. Plug the PC into **ether1**, or the port marked **BOOT**.
4. Run Netinstall as administrator. Turn on **Net booting** and give it a spare address, such as `192.168.88.3`.
5. Unplug the router's power, hold **Reset**, plug the power back in, and keep holding until the router shows up in Netinstall.
6. Select the router and the packages, then click **Install**.

There's a command-line version for Linux. This one starts the router with an empty config:

```bash
sudo ./netinstall-cli -e -i eth0 -a 192.168.88.3 routeros-<version>-<arch>.npk
```

See also: [Fixing bufferbloat with CAKE]({{ '/2026/12/mikrotik-cake-bufferbloat/' | relative_url }}), [Firewall rules for a network with VLANs]({{ '/2026/12/mikrotik-firewall-rules-vlans/' | relative_url }}), [VLAN filtering without locking yourself out]({{ '/2026/12/mikrotik-vlan-filtering/' | relative_url }})
