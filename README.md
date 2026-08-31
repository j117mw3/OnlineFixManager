# OnlineFixManager

**OnlineFixManager** is a Windows desktop application for matching installed games with the Online-Fix catalog, downloading and applying fixes, creating managed backups, restoring vanilla files, inspecting recorded fix files, and managing Steam-specific Online-Fix options from one interface.

The normal Windows release is distributed as an **installer/executable**.  
**Python is not required to install or use the released application.**

## Download

Download the latest Windows release from:

https://github.com/j117mw3/OnlineFixManager/releases/latest

For normal use, download:

**`OnlineFixManager-Setup.exe`**

Run the installer, then launch **Online-Fix Manager** from the installed shortcut.

## Requirements

For the released application:

- Windows 10 or Windows 11
- Microsoft Edge for browser-assisted Online-Fix features
- A valid Online-Fix account/session
- 7-Zip recommended for RAR archive extraction
- Steam only for Steam-specific features such as AppID detection, `-onlinefix`, and automated Steam reinstall recovery

## Features

### Installed Game Scanning

OnlineFixManager can scan:

- One or more Steam libraries
- Steam libraries across multiple drives
- A custom folder containing multiple games
- A single custom game folder

Steam and custom game locations are combined into one installed-games view.

Steam-only actions are enabled only when the selected game has a real Steam AppID.

### Online-Fix Catalog

The application can:

- Match installed games against the cached Online-Fix catalog
- Update the catalog through the built-in browser workflow
- Resume a previous catalog scan from its saved checkpoint
- Start a catalog scan from page 1
- Start from a specific catalog page
- Stop a scan without falsely marking a partially processed page as complete
- Search the catalog locally
- Attempt to find a verified fix for an unmatched installed game

### Fix Downloading

For matched games, OnlineFixManager can:

- Locate available Fix Repair archives
- Download `.rar` and `.zip` fix packages
- Reuse an existing downloaded archive instead of downloading it again
- Reuse an already extracted fix when available
- Extract Online-Fix archives
- Open the installed game folder directly from the application

### Managed Backups

Before applying a fix to a clean game, OnlineFixManager can create a managed backup of the files that will be replaced.

Managed games can then be switched between:

- **FIX ACTIVE** — the Online-Fix files are currently applied
- **VANILLA** — the original backed-up files are currently restored

The backup remains available so the user can switch states without repeatedly rebuilding the backup.

### Fix File Integrity Tracking

OnlineFixManager records the payload of managed fixes so it can identify the exact files associated with a fix.

Recorded information can include:

- Relative file path
- File size
- SHA-256 hash
- Associated game
- Steam AppID when available
- Fix archive information

The **Fix Files** viewer can show whether recorded files are:

- Present and matching
- Changed
- Missing

This provides more reliable detection than depending only on a small list of known Online-Fix filenames.

### Existing Fix Detection

Installed games are checked for known Online-Fix markers and, when available, recorded fix-file signatures.

The manager distinguishes between a clean matched game, a managed fix, a restored vanilla state, an unmanaged fix, Steam launch-option-only state, and mixed states.

### Steam `-onlinefix`

For Steam games with a valid AppID, OnlineFixManager can add or remove the standalone:

```text
-onlinefix
```

Steam launch option.

Other existing Steam launch arguments are preserved.

The application verifies the requested state after changing it and handles Steam's cached configuration more carefully so the change is not immediately overwritten.

### Clean Steam Recovery

If Online-Fix files are detected in a Steam game but no clean managed backup exists, the application avoids creating a backup from already-modified files.

For supported Steam games, **Delete & Reinstall** uses Steam's normal uninstall/install workflow to return the game to a clean state before a new managed backup is created.

Steam's `appmanifest_*.acf` files are not manually deleted by OnlineFixManager.

For custom/non-Steam games without an AppID, the application will instead require the user to restore a clean copy manually.

## Game Statuses

The installed-game and catalog views use status colors to make each game's current state visible.

| Status | Meaning |
| --- | --- |
| **MATCHED** | Installed game matches the Online-Fix catalog, and no fix state is currently detected |
| **FIX ACTIVE** | A managed backup exists, and the Online-Fix fix is currently applied |
| **VANILLA** | A managed backup exists and the original files are currently restored |
| **-ONLINEFIX** | The Steam `-onlinefix` launch argument is present without detected fix files |
| **MIXED** | Online-Fix files and the Steam `-onlinefix` launch argument are both detected |
| **NEEDS BACKUP** | Fix files are detected, but no clean managed backup exists |
| **UNMATCHED** | No catalog match is currently known for the installed game |

## First-Time Setup

On first launch, the built-in setup wizard guides you through the required configuration.

It can help you:

1. Detect or add Steam library folders.
2. Choose the Fix Downloads folder.
3. Choose the Managed Backups folder.
4. Enter the required Online-Fix session cookies.
5. Capture the required cookies through Microsoft Edge when automatic setup is available.

The setup wizard can also be opened again later from **Settings**.

## Online-Fix Session

OnlineFixManager uses these Online-Fix session values:

- `online_fix_auth`
- `cf_clearance`
- `PHPSESSID`

Automatic cookie setup opens Microsoft Edge and follows the real Online-Fix page flow to establish the session the application needs.

If Online-Fix or Cloudflare requires interaction, complete it in the Edge window opened by the setup wizard.

## Local Application Data

Installed releases keep writable user data separate from the replaceable program files.

Persistent application data is stored under:

```text
%LOCALAPPDATA%\Online-Fix Manager\
```

This may include:

```text
config.json
game_cache.json
fix_state.json
fix_inventory.json
```

The application can migrate compatible data from older installs that stored these files beside the executable.

Your configured Downloads and Backups folders may be located elsewhere if you selected custom locations.

### What the files contain

- **`config.json`** — application settings, configured game locations, storage paths, and Online-Fix session values
- **`game_cache.json`** — cached Online-Fix catalog entries and scraper checkpoint information
- **`fix_state.json`** — managed backup/fixed/vanilla state
- **`fix_inventory.json`** — recorded fix-file inventory and hashes

## Updating

To update OnlineFixManager:

1. Download the newest **`OnlineFixManager-Setup.exe`** from the Releases page.
2. Run the installer.
3. Launch the updated application normally.

Current packaged versions separate persistent user data from application binaries so program updates do not need to replace your settings, catalog cache, fix state, or fix inventory.

Older compatible local data is migrated automatically when possible.

## Security and Privacy

Online-Fix session information is stored locally so the application can access the catalog and download server.

**Do not share your `config.json`.**

In particular, do not publish or share:

- `online_fix_auth`
- `cf_clearance`
- `PHPSESSID`

These values may represent an active authenticated browser session.

Managed backups and downloaded fixes may also contain files specific to your installed games and should not be committed to this repository.

## Troubleshooting

### The application says it is not connected

Open **Settings** and run the Setup Wizard or update the Online-Fix session values.

Online-Fix/Cloudflare sessions can expire and may need to be captured again.

### Browser-assisted features do not open correctly

Make sure Microsoft Edge is installed and up to date.

### RAR extraction fails

Install 7-Zip and try the operation again.

### A Steam game is not detected

Use **Scan Games** after confirming the correct Steam library is configured in Settings.

The application reads Steam installation manifests so leftover folders from previously uninstalled games are not treated as installed Steam games.

### A game is outside Steam

Add it from **Settings → Steam & Storage → Custom game folders**.

You can add either a parent folder containing several games or one specific game folder.

### A game has fix files but says NEEDS BACKUP

Do not create a clean backup from already-modified game files.

For a Steam game with an AppID, use the application's clean reinstall workflow when available. For a custom/non-Steam game, restore a clean copy manually first.

## Development

The downloadable Windows release is the recommended way to use OnlineFixManager.

The project itself is written in Python, and the repository may contain development dependency information such as `requirements.txt`, but those dependencies are **not required by users of the packaged Windows release**.

Development/build requirements may differ from the requirements of the installed application.

## Disclaimer

OnlineFixManager is an independent third-party project and is not affiliated with Valve, Steam, Microsoft, AdGuard, or Online-Fix.

Users are responsible for complying with the terms, licenses, and laws applicable to any software, services, files, or content they access or modify with this utility.

## License

Released under the MIT License. See [LICENSE.md](LICENSE.md).
