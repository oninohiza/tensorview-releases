# Tensorview downloads

**[Get Tensorview and pair your devices](https://oninohiza.github.io/tensorview-releases/)**

Control a Windows PC or Mac from another PC, a Mac or an Android device. This repository hosts app downloads and the signed desktop update feed.

## Choose a download

- [Windows Setup](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Setup-x64.exe) or [portable ZIP](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Windows-x64.zip) includes Host and the new Viewer preview. Windows x64 is required. Viewer needs Media Foundation and a build 2 or newer host. Hosting on Windows requires supported NVIDIA NVENC hardware.
- [Mac Viewer](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Mac-viewer.zip) and [Mac Host](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Mac-host.zip) for Apple silicon and macOS 14 or newer.
- [Android Viewer APK](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Android.apk) for ARM64 devices on Android 10 or newer.
- [Release notes and checksums](https://github.com/oninohiza/tensorview-releases/releases/latest)

These are early builds. Mac apps are locally signed and lack Apple notarization. Windows apps lack Authenticode signatures. Your operating system may block installation. Follow your organization's software policy.

## Connect two PCs

1. Install Tensorview on both PCs. Keep them on the same private network or connect them through Tailscale.
2. On the remote PC open **Tensorview Host** from Start. Choose **Pair a device…** for the address and location of your private pairing.key. Keep Host running.
3. Transfer the key privately to your own viewing PC. Open **Tensorview Viewer**, enter the host’s IPv4 address, choose **Open key file…** and select **Connect**.
4. Use the Viewer menu to select a screen or sound device, transfer files or opt into clipboard sharing. To stop sharing the PC, use **Quit Tensorview** on the Host.

Anyone with the key can control the host. Every teammate should pair their own devices. Never put a key, a pairing link or a QR code in a public issue, a group chat or a screenshot.

## Updates

Desktop apps check a signed feed on launch and every six hours. Confirm an update to install and restart. Arrange local access before restarting a host that provides your only remote connection. For Android, download the APK and install it over your previous version.
