<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rystia/swift-vpn/main/.github/assets/icon-dark.png">
    <img src="https://raw.githubusercontent.com/rystia/swift-vpn/main/.github/assets/icon-light.png" width="128" height="128" alt="Swift">
  </picture>
</p>

<h1 align="center">Swift for Windows</h1>

<p align="center">
  The same Swift as on Mac: the bird, three sections, split tunneling by sites and apps,<br>
  the kill switch and the fastest server in one click.
</p>

<p align="center">
  <a href="https://github.com/rystia/swift-vpn/releases/latest/download/Swift-Windows-x64-Setup.exe"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rystia/swift-vpn/main/.github/assets/download-windows-dark.png"><img src="https://raw.githubusercontent.com/rystia/swift-vpn/main/.github/assets/download-windows-light.png" width="294" alt="Download for Windows"></picture></a>
</p>

<p align="center">
  <sub>Windows 11 on Intel or AMD · for ARM see the table below</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rystia/swift-vpn/main/.github/assets/windows-dark.png">
    <img src="https://raw.githubusercontent.com/rystia/swift-vpn/main/.github/assets/windows-light.png" width="260" alt="Swift on Windows, connected">
  </picture>
</p>

## Download

| Your computer | Installer |
|---|---|
| Intel or AMD (most computers) | [Swift-Windows-x64-Setup.exe](https://github.com/rystia/swift-vpn/releases/latest/download/Swift-Windows-x64-Setup.exe) |
| ARM (Snapdragon) | [Swift-Windows-arm64-Setup.exe](https://github.com/rystia/swift-vpn/releases/latest/download/Swift-Windows-arm64-Setup.exe) |

## Install

1. Open the installer. Windows may say it protected your PC, because the app isn't signed with a paid certificate. Click **More info**, then **Run anyway**.
2. Windows asks for permission once: the installer adds a small system service. It creates the virtual network adapter that lets the VPN cover the whole computer.
3. Paste a key or a subscription link and click the bird.

Closing the window doesn't turn the VPN off: Swift stays in the notification area next to the clock.

Requires Windows 11.

## Updates

Swift checks for updates by itself. Every update is signed with an Ed25519 key, and Swift checks the signature and the file before installing.

## Remove

Settings → Apps → Installed apps → Swift VPN → Uninstall. The system service is removed too. Your servers and settings stay on the computer unless you choose to delete them too.

[Back to Swift](README.md)
