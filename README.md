# Stellaris Achievement & Ironman Console Unlocker

English | [简体中文](README_zh.md)

[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#compatibility)
[![Build](https://img.shields.io/badge/build-r9.2-green)](#compatibility)

A native **Windows x64** runtime patch plugin for **Stellaris** that keeps achievements enabled with mods, console commands, and previously flagged saves, unlocks the developer console in Ironman mode, and repairs legacy saves whose active achievement list was stripped. All changes happen strictly in memory—no game files are modified on disk.

## Features

- **Achievements with mods & console**: Removes the runtime checksum restriction and prevents console command execution or loading previously flagged saves from disabling achievements.
- **Ironman console unlocked**: Allows opening (`~`) and running console commands in Ironman saves without altering the `is_ironman` script trigger.
- **Old-save achievement repair**: Installs a minimal 4-byte hook on `CAchievementsManager::Update` to rebuild an empty active achievement list via the engine's `OnGameStart` path. Saving once afterward permanently restores the list in that save file.
- **Clean version display (optional)**: Suppresses the yellow modified-checksum highlight and the "checksum is modified" tooltip on the version string. Can be turned off via a toggle file.
- **Runtime manager guard**: Cross-checks `CAchievementsManager::AccessInstance()` via two independent derivations before maintaining valid manager flags every 200 ms, refusing to write if validation fails.

## Installation

### Prerequisites

Install and enable `stellaris_mod_injector` (proxy DLL or external EXE injector).

### Steps

1. Place `achievement_unlocker.dll` inside a one-level subdirectory under `<Stellaris>/injected_mods/`:

```text
Stellaris/
├── stellaris.exe
├── dxgi.dll                                      # Proxy DLL from stellaris_mod_injector
└── injected_mods/
    └── achievement_unlocker/
        └── achievement_unlocker.dll
```

2. Launch Stellaris normally.

### Disabling & Uninstalling

- **Temporarily disable**: Exit Stellaris and create an empty file named `achievement_unlocker.dllnoinject` next to the DLL. Remove it and restart to re-enable.
- **Uninstall**: Exit Stellaris and delete `injected_mods/achievement_unlocker/`.

## Usage & Toggle Files

No INI configuration is required. Optional empty toggle files placed next to `achievement_unlocker.dll` take effect on the next game launch:

| Toggle File (Next to DLL) | Effect |
| --- | --- |
| `achievement_unlocker_probe_only.txt` | **Probe-only mode**: Resolves all patch sites, manager slot, and the old-save repair hook without modifying any memory. |
| `achievement_unlocker_keep_checksum_warning.txt` | **Keep cosmetic warnings**: Skips the two display-only checksum highlight/tooltip patches while keeping all achievement, console, and old-save features active. |

You can also inspect whether an existing `.sav` file contains an active achievement list using the bundled [`check_save.py`](check_save.py) utility (`python check_save.py <save.sav>`).

### Important Behavioral Notes

- **Immediate unlocks on repaired old saves**: When an old save with an empty achievement list is repaired on load, any achievements whose conditions are already satisfied will unlock on the same tick. Steam unlocks cannot be undone—test on an alternate account if unsure.
- **`debug_achievements` console command**: Ineffective while this plugin is active because the flag monitor resets the simulation-only debug bit (`+0x84`) back to `0` every 200 ms.
- **Multiplayer console**: The Ironman console patches clear the shared Ironman/multiplayer console lock bit, though individual commands and multiplayer UI still enforce their own multiplayer restrictions.

## Compatibility

| Stellaris Version (Windows x64) | Verification | Notes |
| --- | --- | --- |
| `4.5.4` | Offline binary check + r9 main-menu probe | r9 confirmed hook attachment to main menu without loading a save; r9.2 is offline-checked only. |
| `4.2.4`, `4.4.1`–`4.4.6`, `4.5.1`–`4.5.3` | Offline binary check | All 8 byte patches, manager slot cross-check, drift checks, and old-save repair locator verified offline. |
| `3.14.*` | Unsupported (excluded by design) | Rejected safely during signature validation; no bytes written. |

- **Game files**: Untouched on disk.
- **Checksum / Achievements**: Does not alter data checksum calculation; bypasses only the achievement/UI gating checks in memory.
- **Save games**: Standard saves remain compatible after uninstalling; repaired old saves permanently retain the restored achievement list once saved.
- **Multiplayer**: Not verified in live multiplayer sessions.

## Logging & Troubleshooting

Each launch overwrites `achievement_unlocker.log` next to the DLL:

| Log Entry | Meaning |
| --- | --- |
| `patched` / `already patched` | Patch site located uniquely and applied (or already active). |
| `old-save repair hook: hooked (...)` | Old-save achievement list rebuild hook is active. |
| `rebuilt the active achievement list this save carried none of: N entries` | Successfully restored a legacy save's active achievement list in-game. |
| `skipped (cosmetic off)` | Display-layer checksum warning patch skipped via `achievement_unlocker_keep_checksum_warning.txt`. |
| `probe-only mode: resolving and reporting, nothing will be written` | Running in dry-run probe mode. |
| `not found (...)` | Target signature or cross-check did not match on this build; that site is skipped safely. |

- **Reporting issues**: Include your Stellaris version & checksum, Windows version, and the full `achievement_unlocker.log`.

## Known Limitations

- Windows x64 only; `3.14.*` builds are not supported.
- Steam achievement unlock end-to-end verification and `4.6.x` compatibility have not yet been tested in-game on `r9.2`.
- Requires restarting the game after adding or removing toggle files.

## Building from Source

### Requirements

- Windows x64
- MinGW-w64 (`g++` in `PATH`, or set `MINGW_BIN`)

### Build & Offline Verification

```bat
build.bat
cd tools
build_test.bat
build_test\scan_test.exe "X:\Games\Stellaris\stellaris.exe"
```

The built DLL is output to `build/achievement_unlocker.dll`.

## Credits, License & Disclaimer

- Uses Windows system libraries only (no third-party runtime dependencies).
- **Disclaimer**: This is an unofficial community tool and is not affiliated with or endorsed by Paradox Interactive.
