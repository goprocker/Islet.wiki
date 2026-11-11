# Installing

**You need:** Windows 10 1903+ or 11, and Windows PowerShell 5.1 (built into Windows). The Claude Code and Codex hooks also need Node.js on your PATH.

## The installer

1. Download `Islet-Setup-<version>.exe` from the [latest release](https://github.com/goprocker/Islet/releases/latest).
2. Run it. It installs for everyone on the PC, so Windows asks for admin permission once.
3. On first run, the welcome screen asks about **Start with Windows**, notifications and the agent hooks. Nothing changes until you click **Continue**.

The installer also adds a firewall rule named **Islet Phone drop** (private networks only) so your phone can reach Phone drop. Uninstalling removes it.

Updates download from GitHub Releases by themselves and install when you quit Islet.

The user guide comes with the installer: tray → **User guide (PDF)**.

### SmartScreen and Smart App Control

The installer isn't code-signed yet, so:
- **SmartScreen** may say "Windows protected your PC". Click **More info → Run anyway** only if you downloaded it from this repo's releases or islet.loopfound.in.
- **Smart App Control** may block it outright. In that case, [run from source](#run-from-source).

Signing is being worked on; only a real code-signing certificate removes these warnings.

## Run from source

You also need Node.js 22 or 24 and Git.

```powershell
git clone https://github.com/goprocker/Islet.git
cd Islet
npm install
npm start
```

Only one copy of Islet runs at a time, so quit any installed copy first.

## Uninstall

1. Tray → untick **Connect to Claude Code and Codex** and **Start with Windows**.
2. Tray → **Quit** (this puts Windows' notification banners back).
3. **Settings → Apps → Islet → Uninstall**, or delete the folder if you ran from source.
4. Delete `%APPDATA%\islet` to remove your settings, notes and pets.
