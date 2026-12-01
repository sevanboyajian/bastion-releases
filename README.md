<img src="bastion.png" alt="Bastion's icon: a white castle tower on a blue tile" width="96" align="right">

# Bastion

Bastion is a small, hardened web browser for Windows 10 and 11, and as a
preview for the Mac. It runs on the system's own engine (Microsoft Edge's on
Windows, Safari's on a Mac), so sites work as you'd expect, and locks down
the risky parts of a normal browser:

- Trackers, ads and known malware sites are blocked before they're even
  looked up. The blocking bar under the address bar shows what was blocked
  on each page.
- HTTPS only, encrypted DNS, no extensions, WebRTC off by default, and
  dangerous downloads (`.exe`, `.ps1` …) refused.
- An optional browser-only **WireGuard VPN** (Proton VPN, Mullvad or your own
  server) with a built-in kill switch.
- Settings and bookmarks are encrypted on your computer. By default every
  session starts clean (amnesia mode).
- No telemetry and no account: see [what Bastion sends, and to whom](PRIVACY.md).

This repository is where Bastion's **beta** releases are published and where
you report problems. Bastion's source code is private.

## Install on Windows

1. Open the [latest release](https://github.com/sevanboyajian/bastion-releases/releases/latest)
   and download **`bastion-setup-<version>.exe`**.
2. Run it. It installs for your Windows account only and needs no admin
   rights. You'll find Bastion in the Start menu.
3. **Windows will probably warn you**, because Bastion isn't code-signed yet:
   on "Windows protected your PC", click **More info**, then **Run anyway**.

To check your download is the real one, compare its fingerprint with the
SHA-256 listed on the release page. In PowerShell:

```powershell
Get-FileHash .\bastion-setup-<version>.exe -Algorithm SHA256
```

Bastion needs the Microsoft Edge WebView2 Runtime, which Windows 11 and
up-to-date Windows 10 already have.

## Install on a Mac (preview)

Needs macOS 14 (Sonoma) or later on an Apple silicon Mac (M1 or newer).

1. Download **`Bastion-<version>.dmg`** from the
   [latest release](https://github.com/sevanboyajian/bastion-releases/releases/latest),
   open it and drag **Bastion** onto **Applications**.
2. Open Bastion from Applications. It isn't signed by Apple yet, so the
   first time macOS says it can't check it: click **Done**, open **System
   Settings → Privacy & Security**, scroll down and click **Open Anyway**,
   then confirm.
3. Bastion keeps the key to your saved settings in your login Keychain.
   After each update macOS asks once whether Bastion may use it: enter your
   Mac password and click **Always Allow**.

On a Mac, shortcuts use ⌘ instead of Ctrl, and Bastion's menus are also in
the menu bar.

## Updates

Bastion checks this page once a day. When a new version is out, an
**Update** button appears in the toolbar; click it, then **Install and
restart**. Updates are signed: Bastion checks the signature and the download
and refuses anything that doesn't match. Nothing installs without your
click. You can turn the daily check off in ☰ → Settings.

On a Mac, **Install** opens this page instead: download the new `.dmg` and
drag Bastion to Applications again, replacing the old one.

## Report a problem

In Bastion, open **☰ → Send feedback…**, type your name, choose **Defect**
or **Request for new functionality**, and describe it. Bastion fills in your
version and settings; you can edit everything before it goes out. Then
choose:

- **Send by email**: opens your own email app with the report addressed to
  **F3-Fireball@proton.me**. No GitHub account needed, and only Bastion's
  maker sees it. Without an email app, just write to that address.
- **Open GitHub issue**: opens a new
  [issue](https://github.com/sevanboyajian/bastion-releases/issues/new) on
  this page. You need a free GitHub account, and issues are public (your
  name included), so leave out personal details.

The Connection log is only included if you tick it, because it shows which
sites you visited.

If a site doesn't work, click the blocking bar on that page and **Turn off
blocking for** that site. If that fixes it, please report the site so the blocklist can be
fixed for everyone.

## About the "Source code" downloads

GitHub adds **Source code (zip)** and **(tar.gz)** links to every release.
They only contain this page's files (this README, the privacy policy and the
icon).
Bastion's own source code is not published.

## Uninstall

Windows **Settings → Apps → Installed apps → Bastion → Uninstall**. Your
settings, bookmarks and VPN config stay in `%LOCALAPPDATA%\Bastion` until you
delete that folder.

On a Mac, drag Bastion from Applications to the Bin. Your settings stay in
`~/Library/Application Support/Bastion` until you delete that folder.

## License

Bastion is proprietary beta software: invited testers may install and use
it; please don't share the installer. It includes open-source components
under their own licenses, listed in `THIRD_PARTY_NOTICES.md` in the install
folder (in `Bastion.app/Contents/Resources` on a Mac). The HaGeZi
blocklist and the blocking bar's labels (from EasyList) it ships are GPL-3.0
and come as separate files with their licenses.
