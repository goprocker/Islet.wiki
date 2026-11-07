# Troubleshooting

| Problem | Fix |
|---|---|
| Installer blocked or "Windows protected your PC" | The installer is unsigned. See [[Installing#smartscreen-and-smart-app-control]]. |
| Second launch does nothing | Only one copy runs; launching again opens the running copy's settings. Check the tray. |
| Windows banners still show bottom-right | Start Islet normally, not from a sandboxed shell (it can't write the registry). Sign out and in once if needed. |
| Banners stay off after a crash | Start Islet and quit it from the tray, or turn off **Hide Windows banners**. |
| AI coding column is empty or stops updating | `node` must be on your PATH. If you moved Islet or switched between the installed app and source, untick and tick **Connect to Claude Code and Codex** in the copy you use. |
| Codex sessions never appear | Codex asks you to trust new hooks: approve Islet's in `/hooks`. |
| Allow / Deny never shows | The request is held for `permissionWaitSeconds` (default 8). At `0`, Islet never holds requests. |
| Phone can't open Phone drop | PC and phone must be on the same Wi-Fi, and the network must be **Private** in Windows (the firewall rule only covers private networks). The page stops after 10 minutes. |
| No music shown | The player must use Windows media controls. Spotify, browsers and VLC do. |
| Weather is empty | Set a city in Settings. |
| Custom pet won't load | See [[Custom Pets#errors]]. |
| `npm run dist` fails | Run it from PowerShell, not Git Bash. |

Still stuck? Open an [issue](https://github.com/goprocker/Islet/issues/new) with your Windows version, Islet version and what you saw.
