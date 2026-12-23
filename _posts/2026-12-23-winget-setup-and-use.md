---
title: "Winget Setup and Use"
date: 2026-12-23
category: Windows
---

Winget is Microsoft's own package manager. It installs, updates and removes Windows apps from the command line, and it's already on most Windows 10 and 11 PCs.

**Requirements**

- Windows 11, Windows 10 version 1809 or later, or Windows Server 2025

**Check it's there**

```powershell
winget --version
```

If it isn't recognised, register it for your account:

```powershell
Add-AppxPackage -RegisterByFamilyName -MainPackage Microsoft.DesktopAppInstaller_8wekyb3d8bbwe
```

If that fails, install [App Installer](https://apps.microsoft.com/detail/9nblggh4nns1) from the Microsoft Store.

**Find an app**

```powershell
winget search anydesk
winget show --id 7zip.7zip -e
```

Use the ID from the search results when you install. `-e` means exact match, so you don't get something with a similar name.

**Install**

```powershell
winget install --id 7zip.7zip -e
```

**Common apps** (pick what you need)

```powershell
winget install --id Adobe.Acrobat.Reader.64-bit -e
winget install --id Mozilla.Firefox -e
winget install --id Google.Chrome -e
winget install --id VideoLAN.VLC -e
winget install --id WinSCP.WinSCP -e
winget install --id PuTTY.PuTTY -e
winget install --id DominikReichl.KeePass -e
winget install --id Notepad++.Notepad++ -e
```

**Update**

```powershell
winget upgrade
winget upgrade --id Mozilla.Firefox -e
winget upgrade --all
```

The first line only lists what's available. Add `--include-unknown` to the last one to include apps whose current version winget can't read.

To hold an app back from `upgrade --all`:

```powershell
winget pin add --id Mozilla.Firefox -e
winget pin list
winget pin remove --id Mozilla.Firefox -e
```

Add `--blocking` to the first line to stop it being upgraded by name as well.

**Remove**

```powershell
winget list
winget uninstall --id VideoLAN.VLC -e
```

**Copy your apps to another PC**

```powershell
winget export -o C:\Temp\apps.json
winget import -i C:\Temp\apps.json --accept-package-agreements --accept-source-agreements
```

Export tells you which apps it can't match. You'll need to install those yourself.

**Use it in a script**

```powershell
winget install --id 7zip.7zip -e --source winget --scope machine --silent --accept-package-agreements --accept-source-agreements
```

- `--scope machine` installs for all users. It fails if the app only has a per-user installer.
- `--silent` hides the installer.
- The two `accept` options skip the licence prompts.

**Run it as SYSTEM** (Intune, RMM tools)

The `winget` command is set up per user, so SYSTEM can't find it. Use the full path instead:

```powershell
$winget = Get-Item "$env:ProgramFiles\WindowsApps\Microsoft.DesktopAppInstaller_*_x64__8wekyb3d8bbwe\winget.exe" |
    Sort-Object { [version]($_.Directory.Name -split '_')[1] } |
    Select-Object -Last 1 -ExpandProperty FullName

if (-not $winget) { Write-Error 'winget not found'; exit 1 }

& $winget install --id 7zip.7zip -e --source winget --scope machine --silent --accept-package-agreements --accept-source-agreements
exit $LASTEXITCODE
```

Run it in 64-bit PowerShell. SYSTEM isn't officially well supported, and it won't see apps installed in a user's profile, so test it on one PC first.

**If it's playing up**

```powershell
winget source update
winget source reset --force
winget --info
```

Run the reset as administrator. `--info` shows where the logs are.

**Good to know**

- In an administrator window, installers don't show a UAC prompt. Check the ID before you press Enter.
- Don't manage the same app with both winget and Chocolatey. Pick one for each app.

See also: [Chocolatey Setup and Use]({{ '/2019/10/installing-chocolatey/' | relative_url }}), [Microsoft's winget documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/)
