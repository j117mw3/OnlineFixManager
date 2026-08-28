# OnlineFixManager

A Windows desktop manager for matching installed Steam games with the Online-Fix catalog, downloading and applying fixes, creating managed backups, restoring vanilla files, and managing `-onlinefix` Steam launch options from one interface.

## Features

- Scan one or more Steam libraries
- Match installed Steam games against the Online-Fix catalog
- Resume, restart, or begin catalog scans from a specific page
- Checkpoint-safe catalog scanning with a Stop button
- Find fixes for unmatched Steam games
- Download and extract Online-Fix archives
- Reuse already-downloaded/extracted fixes instead of downloading them again
- Create managed backups before applying fix files
- Toggle between fixed and vanilla states
- Detect existing Online-Fix files
- Add or remove the Steam `-onlinefix` launch option
- First-time setup wizard
- Automatic browser-assisted cookie capture
- Dark desktop interface with color-coded game states

## Requirements

- Windows 10/11
- Python 3.10+ recommended
- Microsoft Edge
- Steam
- 7-Zip recommended for RAR archives
- A valid Online-Fix account/session

## Install

Clone the repository:

```bash
git clone https://github.com/j117mw3/OnlineFixManager.git
cd OnlineFixManager
```

Install dependencies:

```bash
py -m pip install -r requirements.txt
```

Run:

```bash
py OnlineFixManager.py
```

## First-Time Setup

On first launch, the setup wizard can:

1. Detect or add your Steam library folders.
2. Select Downloads and Backups locations.
3. Capture the required Online-Fix session cookies automatically through Microsoft Edge, or let you enter them manually.

The program stores local configuration in `config.json`.

## Local Files

The application may create these files and folders while running:

- `config.json`
- `game_cache.json`
- `fix_state.json`
- `Downloads/`
- `Backups/`

These are intentionally excluded by `.gitignore` because they contain local state, paths, downloaded content, or session information.

## Color States

The interface uses color-coded rows to distinguish matched games, Online-Fix-managed games, backup status, `-onlinefix` launch-option state, mixed states, and unmatched games.

## Security

Do **not** commit `config.json`. It can contain active Online-Fix session cookies.

Do not share your `online_fix_auth`, `cf_clearance`, or `PHPSESSID` values.

## Disclaimer

This project is an independent third-party utility and is not affiliated with Valve, Steam, Microsoft, or Online-Fix.

Users are responsible for complying with the terms, licenses, and laws applicable to any software or content they access with this utility.

## License

Released under the MIT License. See [LICENSE.md](LICENSE.md).
