<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/icon-dark.png">
    <img src="assets/icon-light.png" width="128" height="128" alt="Swift">
  </picture>
</p>

<h1 align="center">Swift</h1>

<p align="center">
  A VPN client for Mac, iPhone and Windows.<br>
  The whole device — or just the sites and apps you pick — through the VPN in one tap.
</p>

<p align="center">
  <a href="https://github.com/rystia/swift-vpn/releases/latest/download/Swift.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/get-mac-dark.png"><img src="assets/get-mac-light.png" width="118" alt="Download for Mac"></picture></a>
  <a href="#iphone"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/get-iphone-dark.png"><img src="assets/get-iphone-light.png" width="118" alt="Install on iPhone"></picture></a>
  <a href="WINDOWS.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/get-windows-dark.png"><img src="assets/get-windows-light.png" width="118" alt="Download for Windows"></picture></a>
</p>

<p align="center">
  <sub>macOS 26 on Apple Silicon · iOS 26 · Windows 11 · <a href="https://github.com/rystia/swift-vpn/releases">All releases</a></sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.png">
    <img src="assets/header-light.png" width="880" alt="Swift on Mac, iPhone and Windows">
  </picture>
</p>

## What it does

<table>
  <tr>
    <td align="center" valign="top" width="33%">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-routing-dark.png">
      <img src="assets/iphone-routing-light.png" width="220" alt="Split tunneling on iPhone">
    </picture>
      <br><br>
      <b>Only where you need it</b><br>
      Everything through the VPN, only the sites you pick, or everything except them. Ready-made sets are one tap away.
    </td>
    <td align="center" valign="top" width="33%">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-fastest-dark.png">
      <img src="assets/iphone-fastest-light.png" width="220" alt="Choosing the fastest server">
    </picture>
      <br><br>
      <b>The fastest server</b><br>
      The lightning button measures the servers and connects to the fastest one. Swift can also do it by itself: on schedule, when the network changes or when the server stops responding.
    </td>
    <td align="center" valign="top" width="33%">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-account-dark.png">
      <img src="assets/iphone-account-light.png" width="220" alt="The account page">
    </picture>
      <br><br>
      <b>One account, all your devices</b><br>
      Subscriptions and settings are on every device, encrypted so that the server can't read them.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-traffic-dark.png">
      <img src="assets/iphone-traffic-light.png" width="220" alt="Traffic chart on iPhone">
    </picture>
      <br><br>
      <b>Traffic at a glance</b><br>
      Live speed, session volume and a chart for a day, a week or a year.
    </td>
    <td align="center" valign="top" width="33%">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-widgets-dark.png">
      <img src="assets/iphone-widgets-light.png" width="220" alt="Swift widgets on the Home Screen">
    </picture>
      <br><br>
      <b>Without opening the app</b><br>
      Widgets, Live Activity, Control Center and Shortcuts. On Mac, widgets and the menu bar; on Windows, the notification area.
    </td>
    <td align="center" valign="top" width="33%">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/iphone-search-dark.png">
      <img src="assets/iphone-search-light.png" width="220" alt="Search in Settings">
    </picture>
      <br><br>
      <b>Easy to find your way</b><br>
      Search in Settings understands English and Russian, and ⓘ next to an option explains what it does.
    </td>
  </tr>
</table>

<details>
<summary><b>Everything Swift can do</b></summary>

- **One tap.** Connect, disconnect and switch servers on the home screen. Also from the menu bar on Mac, the notification area on Windows, Control Center, widgets and Shortcuts on iPhone.
- **The fastest server.** The lightning button next to the server measures them all and connects to the fastest one. Swift can do it by itself on schedule. When you move to another network, it looks for the fastest server right away, and if the server stops responding, it switches to another one.
- **All the popular protocols.** VLESS (Reality, Vision, XHTTP, WebSocket, gRPC), VMess, Trojan, Shadowsocks, Hysteria 2, TUIC, WireGuard and SOCKS — powered by Xray and sing-box.
- **Subscriptions and keys.** Paste a subscription link or server keys, or scan a QR code. Subscriptions update by themselves, and Swift shows the remaining traffic and the expiry date when your provider reports them. If the subscription's site doesn't open through the current server, Swift gets the list through another one and leaves the VPN as it is.
- **Split tunneling.** Everything through the VPN, only the sites you pick, or everything except them. Sites, whole zones like .ru, IP addresses and subnets, plus ready-made sets: YouTube, Telegram, ChatGPT, WhatsApp, Signal, Gemini and more. On Mac and Windows — apps too.
- **Ad and tracker blocking** in every app at once.
- **Kill switch.** If the VPN drops, nothing goes to the internet around it until Swift reconnects. With the kill switch off, Swift still restores the VPN by itself and tells you that sites open without it meanwhile.
- **Fragmentation** helps get past blocking.
- **Latency your way.** A quick TCP check of every server, or a real request through each one: choose in Settings.
- **One account, all your devices.** Sign in with an email code, and your subscriptions are on every device. Settings can be the same everywhere, separate on each device, or shared part by part, and you can copy them from another device. Reinstalled Swift? Sign in, and this device gets its own settings back. Everything is encrypted on your device, so the server can't read it. An account is optional: without one, everything stays on the device.
- **You decide what your provider sees.** When Swift refreshes a subscription, it can send the provider a random device ID with the device's system, a made-up device, or neither.
- **Traffic.** Live speed, session volume and a usage chart.
- **Native look.** Light and dark themes, a light or dark app icon, search in Settings, English and Russian.
- **On Mac and Windows** torrents can bypass the VPN.

</details>

## Install

### Mac

[Download Swift.dmg](https://github.com/rystia/swift-vpn/releases/latest/download/Swift.dmg) and drag Swift to Applications. Requires an Apple Silicon Mac with macOS 26 or later.

<details>
<summary>Step by step</summary>

1. Download [Swift.dmg](https://github.com/rystia/swift-vpn/releases/latest/download/Swift.dmg) and drag Swift to Applications.
2. On first launch macOS says it can't verify the developer. Open System Settings → Privacy & Security and click **Open Anyway**.
3. Swift asks for your Mac password once to install a small system service. It creates the virtual network adapter that lets the VPN cover the whole Mac.
4. Paste a key or a subscription link and click the bird.

</details>

### iPhone

Swift for iPhone goes on from a Mac with **IPA Installer**, a small app from this repository that signs Swift and installs it over the cable. Requires iOS 26 or later. IPA Installer needs an Apple Silicon Mac with macOS 26.

<details>
<summary>Step by step</summary>

1. On a Mac, download [IPA-Installer.dmg](https://github.com/rystia/swift-vpn/releases/latest/download/IPA-Installer.dmg), drag IPA Installer to Applications and open it. On first launch click **Open Anyway** in System Settings → Privacy & Security, as for Swift. Your own certificate doesn't need Xcode.
2. Download [Swift-iOS-unsigned.ipa](https://github.com/rystia/swift-vpn/releases/latest/download/Swift-iOS-unsigned.ipa) and drop it onto the IPA Installer window.
3. Connect the iPhone with a cable, unlock it and tap **Trust**.
4. Choose **Own certificate**: your .p12 with its password and the provisioning profiles. They need **Network Extensions** (Packet Tunnel) and **App Groups**; one profile can sign the app and both of its extensions (the VPN and the widget). Click **Sign and Install**. A free Apple ID installs Swift too, for 7 days, but the VPN won't start, and this way needs Xcode (free in the App Store).
5. If the iPhone asks, turn on Developer Mode (Settings → Privacy & Security → Developer Mode) or trust the developer (Settings → General → VPN & Device Management).
6. Open Swift, allow it to add a VPN configuration, then paste a key or a subscription link.

You can also sign Swift-iOS-unsigned.ipa with the same kind of profile in ESign, Feather, Sideloadly, zsign or a similar app.

</details>

### Windows

Download the installer and open it: [Swift for Windows, step by step](WINDOWS.md). Requires Windows 11.

## Updates

On Mac and Windows, Swift checks for updates and installs them when you click **Update**. On iPhone, Swift checks for updates too: in Settings → Updates it downloads the new version and hands it to your signing app. With IPA Installer, download the new Swift-iOS-unsigned.ipa on the Mac and install it the same way, with the same certificate: Swift keeps its settings.

Every update is signed with an Ed25519 key, and Swift checks the signature and the file before installing, so a forged version won't get in even if someone tampers with the files.

## Security and privacy

- **No telemetry.** Swift collects no statistics. Besides your servers and subscriptions, it only contacts gstatic.com and cloudflare.com to measure latency and check the connection, DNS servers (Cloudflare by default, or the one you choose; on iPhone with the kill switch on, also Google's, to find your VPN server), this page for updates and, only if you sign in to an account, the account server.
- **Encrypted data.** Servers, keys and subscription links are stored encrypted (AES-GCM).
- **What the account server sees.** Your subscriptions and settings reach it already encrypted with a key that only your devices have. It keeps your email only as a keyed hash. Whoever runs the server can see your email while you sign in, your IP address, device names and how many subscriptions you have, but not your nickname, servers or settings. The email with the code is sent through Google's mail. You can delete the account in Swift at any time.
- **A strict service on Mac and Windows.** The system service only takes commands from Swift itself and checks every request.
- **Honest warnings.** Swift tells you when a subscription comes over plain http, a server has no encryption or its certificate checks are turned off.

## License

Swift is free. It bundles [sing-box](https://github.com/SagerNet/sing-box) (GPL-3.0) and [Xray-core](https://github.com/XTLS/Xray-core) (MPL-2.0) — their source code is available at those links.
