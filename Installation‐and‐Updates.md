# Installation and Updates

## Downloads

Current version: **0.18.0**. Every file is also listed under **Assets** on the [release page](https://github.com/xel9-update/xel9-cleaner/releases/tag/XEL9-C-v0.18.0). All releases: [Releases](https://github.com/xel9-update/xel9-cleaner/releases).

| System | File | Download |
|---|---|---|
| Windows 10/11 (64-bit) | Installer `.exe` (most people want this) | [XEL9-C_0.18.0_x64-setup.exe](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_x64-setup.exe) |
| Windows (deploying to many PCs) | MSI package | [XEL9-C_0.18.0_x64_en-US.msi](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_x64_en-US.msi) |
| macOS (Apple silicon and Intel) | `.dmg` | [XEL9-C_0.18.0_universal.dmg](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_universal.dmg) |
| Linux (64-bit) | `.AppImage`, runs without installing | [XEL9-C_0.18.0_amd64.AppImage](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_amd64.AppImage) |
| Ubuntu / Debian | `.deb` | [XEL9-C_0.18.0_amd64.deb](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C_0.18.0_amd64.deb) |
| Fedora / openSUSE | `.rpm` | [XEL9-C-0.18.0-1.x86_64.rpm](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/XEL9-C-0.18.0-1.x86_64.rpm) |

Installing the app also installs the `x9c` command-line tool. If you only want the command-line tool:

| System | Download |
|---|---|
| Windows | [xel9-c-cli-0.18.0-windows-x86_64.zip](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/xel9-c-cli-0.18.0-windows-x86_64.zip) |
| macOS | [xel9-c-cli-0.18.0-macos-universal.zip](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/xel9-c-cli-0.18.0-macos-universal.zip) |
| Linux | [xel9-c-cli-0.18.0-linux-x86_64.tar.gz](https://github.com/xel9-update/xel9-cleaner/releases/download/XEL9-C-v0.18.0/xel9-c-cli-0.18.0-linux-x86_64.tar.gz) |

See the [Command-Line Guide](Command-Line-Guide) for terminal usage.

## First start

A short welcome window explains three promises: finding is not deleting, your documents and photos are not picked for you, and what is removed can be brought back. It also has a box "Tell me when a new version is out". If you leave it ticked and click **Get started**, update checks at startup are turned on. Close the window with Esc to leave them off.

- **Windows:** if you are an administrator, Windows asks whether to run the app as administrator. Say yes to scan and clean system items too. You can say no and still use the app. To stop the question, turn off "Ask for administrator rights at startup" in Settings → General.
- **macOS:** if Full Disk Access is off, a window explains how to turn it on. Without it the app cannot see some folders, and the results may be smaller than the real amount.

## Updating

### From inside the app

Open Settings → **Updates** and click **Check now**, or turn on **Check for updates when the app starts**. When a new version is available you see what's new, then click **Install and restart**. The app does not install while a clean is running.

- Update checks are **off by default**. If you never use them, the app never connects to the internet.
- Only the current version and the type of operating system are sent. File names and contents are never sent.
- Downloaded updates are checked against the public key built into the app and are not installed if the signature does not match.
- The Linux AppImage updates itself. Linux `.deb` and `.rpm` installs only get a notice; download and install the new package yourself.

### Installing over the old version

If you don't use in-app updates, or an update failed, download the newest installer and **install it over the existing app**. Your settings are kept.

1. Download the file for your system from the table above, or from the [Releases](https://github.com/xel9-update/xel9-cleaner/releases) page for a newer version.
2. (Recommended) Check the file with `SHA256SUMS` from the same release.
   - macOS: `shasum -a 256 -c SHA256SUMS --ignore-missing`
   - Linux: `sha256sum -c SHA256SUMS --ignore-missing`
   - Windows (PowerShell): compare `Get-FileHash .\XEL9-C_0.18.0_x64-setup.exe -Algorithm SHA256` with the matching line in `SHA256SUMS`
3. Install it.
   - **Windows:** close the app and run the downloaded `-setup.exe`. It installs over the old version (if you installed with `.msi`, run the new `.msi`).
   - **macOS:** quit the app, open the `.dmg`, drag the app into **Applications** and choose **Replace**.
4. Open the app and check the version under Settings → **About**.

## Download safely

- Get XEL9-C **only from this repository or https://www.xel9.com**. Do not run copies from anywhere else. Settings → **About** shows where the real app is downloaded from and who signs it on macOS, so you can spot fakes.
- The macOS app is signed with an Apple Developer ID and notarized. Windows files are signed by "1Pixel Inc." from the next version on; 0.18.0 is not yet signed.
- If Windows SmartScreen warns you the first time, make sure the file came from this repository or the website, then click "More info → Run anyway".
- To report a security problem, use the contact details on the website.
