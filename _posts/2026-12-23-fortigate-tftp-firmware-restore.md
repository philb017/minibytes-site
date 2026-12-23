---
title: "Restoring FortiGate firmware over TFTP from the boot menu"
date: 2026-12-23
category: FortiGate
description: "Reload FortiOS from the console when a FortiGate won't boot, using the BIOS menu and a TFTP server."
---

If a FortiGate won't boot, you can reload its firmware from the BIOS menu with a console cable and a TFTP server on your laptop.

**This resets the firewall to factory defaults.** You'll need a config backup to get your settings back.

## Try the backup firmware first

Most FortiGates keep a second firmware image. Booting from it is quicker than TFTP and doesn't erase the boot device.

1. Connect to the console and power cycle the firewall.
2. Press a key at `press any key to display configuration menu`.
3. Press `B` to boot the backup firmware and make it the default.

The backup image comes with the config from when it was last in use, so check for missing changes. If it doesn't boot either, carry on with TFTP.

## What you need

- A console cable and a terminal program such as PuTTY
- An Ethernet cable from your laptop to the FortiGate
- A TFTP server, such as Tftpd64
- The firmware for your **exact model**, from the Fortinet support site
- Your latest config backup, and its password if it's encrypted

Use the same FortiOS version the backup came from. You can upgrade once everything is working. A backup may not restore onto an older version.

## 1. Set up the laptop

1. Put the firmware in an empty folder and rename it `image.out`. Long filenames can cause "file not found" errors. Turn on file extensions in Windows so you don't end up with `image.out.out`.
2. Check the download against the checksum on the support site:

```powershell
Get-FileHash .\image.out -Algorithm SHA512
```

3. Set the laptop's Ethernet port to `10.10.10.1`, mask `255.255.255.0`.
4. Turn off Wi-Fi, and allow the TFTP server through Windows Firewall.
5. Start the TFTP server, and point it at the firmware folder and the `10.10.10.1` address.

## 2. Get into the boot menu

Set the console to 9600 baud, 8 data bits, no parity, 1 stop bit and no flow control.

Power cycle the FortiGate and watch for this:

```
Please wait for OS to boot, or press any key to display configuration menu.
```

Press a key straight away, as you only get a few seconds. You should see something like this:

```
[C]: Configure TFTP parameters.
[R]: Review TFTP parameters.
[T]: Initiate TFTP firmware transfer.
[F]: Format boot device.
[I]: System information.
[B]: Boot with backup firmware and set as default.
[Q]: Quit menu and continue to boot.
[H]: Display this list of options.
```

- **No menu?** The unit may be in restricted mode. Power cycle it and press Ctrl+B during boot.
- **Older models** show `[G]: Get firmware image from TFTP server` instead. Press `G` and it asks for the server address, local address and filename in turn.

## 3. Set the TFTP details

Press `C`, then set each of these:

| Key | Setting | Example |
| --- | --- | --- |
| `P` | Port your laptop is plugged into | WAN1 or MGMT |
| `D` | DHCP mode | Off |
| `I` | FortiGate's temporary address | 10.10.10.115 |
| `S` | Subnet mask | 255.255.255.0 |
| `T` | TFTP server (your laptop) | 10.10.10.1 |
| `F` | Firmware filename | image.out |

You don't need a gateway or VLAN when the laptop is plugged straight in.

Press `R` to review the settings and `N` to ping the laptop. If the ping fails, check that the cable is in the port you chose. Windows Firewall may also be blocking it, so a failed ping doesn't always mean TFTP will fail. Press `Q` to go back to the main menu.

## 4. Format the boot device, if you need to

You can often skip this. Use it if the boot device is corrupt, for example if you've seen `OPEN BOOT DEVICE FAILED`, or if a normal reload didn't work.

**Formatting erases both firmware images and the config.** After this, TFTP is your only way back, so make sure the laptop and firmware are ready first.

Press `F` and type `yes`. If the firewall restarts, get back into the menu and check that the TFTP settings are still there.

## 5. Load the firmware

Press `T`. A row of `#` characters means it's downloading. Repeated `T`s mean it's timing out.

When it finishes, you'll see:

```
Save as Default firmware/Backup firmware/Run image without saving:[D/B/R]?
```

Press `D`, and `Y` if it asks you to confirm. Answer promptly, because some models cancel and reboot if you wait too long.

**Don't cut the power while it's writing.** It restarts by itself, and the first boot can take several minutes.

## 6. Restore the config

1. Move your laptop to the internal or MGMT port and set it to `192.168.1.10`, mask `255.255.255.0`.
2. Log in at `https://192.168.1.99` as `admin` with no password, and set a new one.
3. Check the version matches your backup with `get system status`.
4. Restore the backup from the admin menu at the top right, under **Configuration > Restore**.

To do it from the console instead, with your laptop's address and backup filename:

```
execute restore config tftp backup.conf 192.168.1.10
```

The firewall reboots again. Afterwards, look for settings that didn't load and update the security databases:

```
diagnose debug config-error-log read
execute update-now
```

Then check the internet, VPNs, licences and, if you use it, the FortiManager connection.

**Things that catch people out**

- **Private data encryption:** if this was turned on, you need the original key or the saved passwords and keys won't load.
- **HA pairs:** rebuild the unit on its own. Match the firmware and HA settings before you reconnect it, so it doesn't push a blank config to the working one.
- **Lost admin password:** restoring the backup brings the old password back. You'd need to remove that account's `set password` line from an unencrypted copy first.

## If it doesn't work

| Problem | Check |
| --- | --- |
| Repeated `T`s, or it can't connect | Right port, laptop address, Windows Firewall, Wi-Fi off, and TFTP security set to none |
| `tftp error 1` or file not found | The name is exactly `image.out` and it's in the TFTP server's folder |
| `This firmware image is not certified` | You have the right image for the model, downloaded from Fortinet, and the checksum matches |
| Boots, but the config won't restore | The model and FortiOS version match the backup |
| Fails again after formatting | Probably a hardware fault. Save the console output and open a support ticket |

It's possible to lower the BIOS security level to get past the "not certified" error. Don't do that for a normal restore. A genuine release from Fortinet should pass, so the error usually means something is wrong with the file.

## Sources

- [Formatting and loading FortiGate firmware image using TFTP](https://community.fortinet.com/fortigate-3/technical-tip-formatting-and-loading-fortigate-firmware-image-using-tftp-99151)
- [Installing firmware from system reboot](https://community.fortinet.com/t5/FortiGate/Technical-Tip-Installing-firmware-from-system-reboot/ta-p/190793)
- [BIOS-level signature and file integrity checking](https://docs.fortinet.com/document/fortigate/7.6.2/administration-guide/249947)
