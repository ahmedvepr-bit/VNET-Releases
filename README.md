# VNET — Releases

Downloads for **VNET**, a per-app network usage monitor for Windows 10/11 (x64), developed by Valentino.

This repository contains only release files — no source code.

## Download

Open the [latest release](https://github.com/ahmedvepr-bit/VNET-Releases/releases/latest) and download:

| File | What it is |
|---|---|
| `VNET_Setup.exe` | Installer (Windows 10/11, 64-bit). Nothing else needs to be installed. |
| `VNET_Setup.exe.sha256` | SHA-256 checksum of the installer. |

An Android app (`VNET.apk`) will be published here later.

## Verify the download

In PowerShell, in the folder where you saved both files:

```powershell
(Get-FileHash .\VNET_Setup.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\VNET_Setup.exe.sha256
```

The two values must be identical. VNET's built-in updater does this check automatically and refuses an installer that does not match.

## Updates

VNET checks this repository once a day (and from **About → Check for updates**). When a newer release is available it shows the release notes and can install it in place; your settings and usage history are kept.

## Privacy

VNET stores all usage data only on your PC (`C:\ProgramData\VNET`). The optional speed test uses [M-Lab](https://www.measurementlab.net/); M-Lab publishes test results, including your IP address, as open research data ([M-Lab privacy policy](https://www.measurementlab.net/privacy/)).

## Support

ahmed.vepr@gmail.com
