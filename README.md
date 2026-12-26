# ArcSync

**Your games. Your progress. Your cloud.**

[Download for Windows](https://github.com/Rezerv-EM/ArcSync/releases/latest) · [Website](https://rezerv-em.github.io/ArcSync/) · [Release history](CHANGELOG.md) · [Русский](README.ru.md)

A free Windows game launcher and save-game sync tool. One library for quick launch, backups and playtime. Your saves go to **your own cloud folder**, not ArcSync servers.

**Windows 10 / 11 · x64 · Russian & English · No ArcSync subscription · No telemetry**

![ArcSync home — installed games and quick launch](docs/assets/home.webp)

## What's new in 0.1.9

**ArcSync Cast for Windows (experimental)**

- Built-in Windows-to-Windows streaming: start sharing on the gaming PC in **Settings → Streaming**. On the second PC, open the invitation from the shared ArcSync cloud folder, compare the matching code on both computers and connect. Previously paired PCs reconnect automatically over the local network or the encrypted iroh relay.
- H.264 at 720p30 or 720p60, stereo audio, keyboard and mouse. F8 toggles mouse capture, F12 ends the session.
- The bundled Android app now controls the desktop: taps land where you touch, long-press starts a drag, two fingers scroll, and the cursor is drawn at its real position. Added on-screen keys and shortcuts (Del, Enter, Tab, arrows, Ctrl+A/C/V, Win+D, Alt+F4, F1–F12) and a gamepad-as-mouse mode in desktop sessions.
- Cloud pairing and internet streaming are still experimental: they were not confirmed between two different cities. Latency on older laptops and game compatibility have not been verified. XInput on the host may require ViGEmBus.

**Settings**

- New section navigator (General, Sync, Storage, Appearance, Streaming, Remote access, Support) with cards, switches and collapsible groups instead of one long form. The navigation collapses to icons on narrow windows, and theme selection uses preview buttons.
- The Remote access page (Tailscale) is a PC-side preview so far; phone and TV clients do not use the tunnel yet.

**Library and game detection**

- Recognize more games from their files: Paradox/Clausewitz titles from the launcher manifest and game data, modular builds such as Civilization VII from their module manifests, and Windows GDK packages from `MicrosoftGame.config`. Metadata reads are capped, and manifests that point outside the installation are rejected.
- **Delete game** in the card menu: ArcSync uses Steam or the discovered uninstaller, deletes directly only for a verified standalone installation, re-checks the plan and blocks shared, system and related folders.
- Removing a game takes effect immediately: the presence cache is reset, Home and Library refresh, and a rescan runs. Reinstalling the game brings it back without waiting.
- Library loads in the background; Home and Library keep their layout during page changes; Home restores its cached snapshot from the tray and refreshes real data in the background. Opening pages and returning from the tray no longer use entrance animations.

**Saves and sync**

- Fixed save-folder ownership: a `Saved` folder of another product no longer pulls that product's saves into the wrong game's map, protection status or cloud sets. Known product names, aliases and merged folder names are checked in discovery, protection status, the cloud index and restore.
- Save auto-selection: a root named `Saves` keeps its name in relative paths, so large manual saves are no longer quarantined; console saves without a name (`DATA` with INDEX/NAME/sce_sys markers) are recognized. Multi-root status uses current root records, and old rejected records without confirmed cloud files no longer affect the status.

**Playtime**

- Playtime is counted once per game: cards, the showcase, game charts and Analytics use one projection over confirmed name aliases. Legacy totals without sessions take the maximum counter and the maximum per day instead of adding duplicates; new intervals go to the canonical game only when it is in the foreground in both neighbouring samples.
- Optional per-game corrections (`runtime/playtime_corrections.json`) adjust inflated legacy totals by adding later growth to a chosen estimate. Raw counters, daily history and saves are kept; all screens use one time format.

**Interface and artwork**

- The navigation rail measures its labels, so “Backups” and “Check for updates” are no longer clipped.
- Background artwork refresh requests only missing covers and banners, without the global progress bar or overlays on ready cards. Failed lookups remember their attempt count between restarts and respect the real retry pause; manual refresh is still available.
- Images are evicted from the cache instead of clearing it completely; duplicate `SizeChanged` subscriptions are gone; the banner appears after it has been decoded.

**Installation**

Use the update check in the sidebar of ArcSync 0.1.8, or run the attached installer over your existing installation. Requires Windows 10 (build 19041+) or Windows 11, x64. The installer is unsigned. Its SHA-256 is listed in the attached `SHA256SUMS.txt`.

[Русское описание изменений →](README.ru.md#что-нового-в-019)

## Features

- Launch installed games from one library and track playtime.
- Discover saves and back them up to your chosen cloud folder.
- Restore progress after reinstalling Windows or moving to another PC.
- Stream games to an Android phone, Android TV or PSP (servers run only on demand).
- Keep backup history and a synchronization log.
- Work in the system tray, with event-based and scheduled sync.

Use OneDrive, Google Drive, Dropbox, Yandex Disk, MEGA, Nextcloud, or another folder managed by your installed cloud client. Games with their own store cloud are shown separately to avoid duplicate synchronization.

## Streaming add-ons (alpha)

Play the games of your ArcSync library on other screens. The streaming servers come with ArcSync 0.1.5+ and run only on demand.

| Add-on | What it does |
|---|---|
| [ArcSync Cast for Android](https://github.com/Rezerv-EM/ArcSync-AndroidCast) | Your library and PC game streaming on the phone |
| [ArcSync Cast TV](https://github.com/Rezerv-EM/ArcSync-AndroidCastTV) | The same on Android TV, made for the remote |
| [ArcSync for PSP](https://github.com/Rezerv-EM/ArcSync-PSPCast) | Your library and PC game streaming on a PlayStation Portable |

## Interface

### Library

![ArcSync — Library](docs/assets/library.webp)

### Game details

![ArcSync — Game details](docs/assets/game.webp)

### Backups

![ArcSync — Backups](docs/assets/backups.webp)

### Analytics

![ArcSync — Analytics](docs/assets/analytics.webp)

Screenshots show the Russian interface with example data. English is available in Settings.

## Install or update

1. Download **`ArcSync_Setup_<version>.exe`** from the [latest release](https://github.com/Rezerv-EM/ArcSync/releases/latest).
2. Compare its SHA-256 with `SHA256SUMS.txt` attached to the **same release**.
3. Run the installer. To update, use the existing install directory; uninstalling first is not required.
4. Select your cloud folder on first run. Change language in **Settings → General**.

.NET and Windows App SDK are bundled. Requires Windows 10 build 19041+ or Windows 11, x64, administrator rights and approximately 160 MB of disk space.

### Verify your download

```text
certutil -hashfile ArcSync_Setup_<version>.exe SHA256
```

The installer is not code-signed. SmartScreen may warn about an unknown publisher. This warning is not proof of safety: use official release files and verify their checksum.

## Privacy and data

- No telemetry, advertising or mandatory ArcSync account.
- Saves go only to your selected cloud folder.
- Local settings, logs and cache live in `%LOCALAPPDATA%\ArcSync` for a normal installation.
- ArcSync does not automatically clean your cloud folder or delete other files there.
- Removing a game does not remove saved backups.
- Artwork and descriptions are fetched from external sources using the game title.

## Feedback and licensing

Report bugs in [Issues](https://github.com/Rezerv-EM/ArcSync/issues). Include the app version, Windows version and steps to reproduce. Remove personal paths and private information from logs before posting.

ArcSync is free to use. Application source code remains private; this repository contains releases, documentation and the website. See [EULA](EULA.txt) and [third-party notices](THIRD_PARTY_NOTICES.md). Game names and images belong to their respective owners.
