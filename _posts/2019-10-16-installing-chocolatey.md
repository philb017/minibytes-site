---
title: "Chocolatey Setup and Use"
date: 2019-10-16
category: Windows
---

Chocolatey installs and updates Windows apps from the command line. On Windows 10 and 11, [winget]({{ '/2026/12/winget-setup-and-use/' | relative_url }}) is already built in, so you may not need this.

*Updated December 2026 for Chocolatey 2.x.*

**Requirements**

- A supported version of Windows or Windows Server
- PowerShell 3 or later
- .NET Framework 4.8 (the installer tries to add it if it's missing, and you may need to restart)

**Install**

Open PowerShell as administrator:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
[System.Net.ServicePointManager]::SecurityProtocol = 3072
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

This runs a script straight from the internet, so [read it first](https://community.chocolatey.org/install.ps1). Then open a new window and check it worked:

```powershell
choco --version
```

**Base setup**

```powershell
choco install adobereader 7zip anydesk -y
```

**Individual apps** (pick what you need)

```powershell
choco install firefox -y
choco install googlechrome -y
choco install vlc -y
choco install winscp -y
choco install putty -y
choco install keepass -y
```

**Find and list**

```powershell
choco search notepadplusplus
choco list
choco outdated
```

`choco list` now only shows what's installed. The old `--local-only` and `-lo` options were removed in version 2 and give an error, so take them out of any scripts.

**Update**

```powershell
choco upgrade chocolatey -y
choco upgrade all -y
```

To hold an app at its current version:

```powershell
choco pin add -n=firefox
choco pin list
choco pin remove -n=firefox
```

**Copy your apps to another PC**

```powershell
choco export C:\Temp\packages.config
choco install C:\Temp\packages.config -y
```

**Uninstall an app**

```powershell
choco uninstall vlc -y
```

**Good to know**

- Most community packages aren't made by the software vendor. Check the package page before you install something new.
- For a lot of PCs, Chocolatey recommends hosting packages on your own repository instead of using the public one.
- Don't manage the same app with both Chocolatey and winget. Pick one for each app.
- Get antivirus from the vendor or your management console, not from here.

See also: [Winget Setup and Use]({{ '/2026/12/winget-setup-and-use/' | relative_url }}), [Assign a static ip address]({{ '/2019/10/assign-a-static-ip-address/' | relative_url }}), [Eset Antivirus]({{ '/2021/10/eset-antivirus/' | relative_url }})
