# OnlineFixManager

**OnlineFixManager** helps Windows players find, install, and manage Online-Fix files. It keeps clean backups and manages Steam’s separate `-onlinefix` launch option.

[Download the latest release](https://github.com/j117mw3/OnlineFixManager/releases/latest) · [View all releases](https://github.com/j117mw3/OnlineFixManager/releases)

![OnlineFixManager main screen with the grouped game actions](docs/images/main-dock.png)

## Quick start

1. Download and run **OnlineFixManager-Setup.exe**. Python is not required.
2. Add your Steam libraries or custom game folders and choose where downloads and backups should be stored.
3. Connect an Online-Fix session in Setup. Sign in or complete any site check in the Microsoft Edge window.
4. Select a matched game and choose **Backup & Install Fix**. A clear game/fix match installs automatically, backing up originals before overwriting them. If the destination is uncertain, review the in-app file list and preview before confirming.
5. Launch and test the game. **Confirm it works** records your test for the current build; it does not change backup status.

The install window shows when files are downloading, extracting, backed up, and placed.

![OnlineFixManager showing live fix installation progress](docs/images/install-progress.png)

## Files and Steam options

Online-Fix files and Steam’s `-onlinefix` launch option do different things. Fix files are copied into the game folder and may replace files. The Steam option tells Steam to display the game as running; it does not install files. Use either option, both, or neither, depending on the game.

**Download Fix Only** saves an archive without installing it. If a saved fix and clean backup are available while the game is vanilla, **Apply Saved Fix** installs it. **Restore Original Files** restores backed-up files and removes managed fix files.

## Downloads and requirements

- **Setup** (`OnlineFixManager-Setup.exe`): recommended for installation or upgrade.
- **Portable** (`OnlineFixManager-Portable-X.X.X.X.rar`): extract the whole folder and run `OnlineFixManager.exe`.
- **SHA256SUMS.txt**: verify the download before opening it.

Requires Windows 10 or 11. Edge is used for browser-assisted features. An Online-Fix session is needed for downloads; Steam is needed only for Steam-specific actions. 7-Zip is recommended for RAR extraction. The release uses a self-issued certificate, so Windows may show an unknown-publisher warning.

## Privacy and help

Settings, catalog cache, fix records, and session cookies are stored locally under `%LOCALAPPDATA%\Online-Fix Manager\`. **Do not share `config.json`**; it can contain active session cookies. Your Downloads and Backups folders can be elsewhere.

If a game has untracked fix files but no clean backup, do not back up modified files. Restore a clean copy or use the supported Steam repair workflow first. If downloads fail, refresh the Online-Fix session in Setup. If RAR extraction fails, install 7-Zip.

Released under the MIT License; see [LICENSE.md](LICENSE.md). OnlineFixManager is independent and is not affiliated with Valve, Steam, Microsoft, or Online-Fix.
