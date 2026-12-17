# Tensorview desktop releases

Tensorview connects a Mac viewer to a Windows PC or another Mac over your network or Tailscale. This repository hosts desktop downloads and a signed update feed.

## Downloads

- [Mac viewer](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Mac-viewer.zip) for Apple Silicon, macOS 14 or newer
- [Mac host](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Mac-host.zip) for Apple Silicon, macOS 14 or newer
- [Windows host](https://github.com/oninohiza/tensorview-releases/releases/latest/download/Tensorview-Windows-x64.zip) for x64 Windows with supported NVIDIA hardware
- [Release notes and checksums](https://github.com/oninohiza/tensorview-releases/releases/latest)

These are early builds. The Mac apps use a local signing identity and are not notarized. The Windows executable has no Authenticode signature. Your operating system may decline to open them. Only install software from a source you trust.

## Getting started

Install the host on the computer you want to reach. Run the viewer on your Mac and choose the host's pairing key. Transfer that key privately. Anyone with the key can control the host. Never include keys in public issues, screenshots or release files.

In the viewer's **Session** menu, **Transfer Files…** exchanges files with the host's Downloads/Tensorview folder. For clipboard sharing, enable **Share Clipboard**, then **Share Files and Images This Session**. Copy something new. Wait until the copy has finished before pasting. Clipboard file transfers support regular files up to 32 MiB combined, with at most 32 files. Both sides keep temporary copies to support pasting.

## Updates

Build 1 and later check the public release feed on launch and every six hours. Open the Mac viewer's Session menu, the Mac host menu bar item, or the Windows host controls to check or install. Confirm to restart the app. Each app checks the release signature and verifies the download before installation. Keep existing pairing keys when upgrading older installations. Arrange local access before restarting a host that provides your only remote connection.
