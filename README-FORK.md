# Fork notes — v0.2.0 fork2 (CI #66 base + quality-of-life)

This fork of [Rinto02/rise-of-the-tomb-raider-android-aot](https://github.com/Rinto02/rise-of-the-tomb-raider-android-aot)
(MIT) packages changes tested on a POCO X7 Pro (Mali-G720 MC7,
Dimensity 8400, Android 15) plus a companion mod importer app.
The game code itself is unchanged; the changes below are in the
release APK, and the companion app is open source in its own repo.

## Current release: v0.2.0-fork2

Updated to the author's test-build base **CI #66** (versionCode 1066),
which already includes the DLC answer fix (Steam shim answers
"DLC installed = yes", content only from your own copy), detection of
the game folder at `Android/media/com.rottr.android/game`, a PT-BR
launcher with 178 strings, and Export Saves to Download.

Fork additions on top:

- **Import Saves** — from `Android/media/com.rottr.android/saves` or
  from an exported save `.zip`, with validation and confirmation.
- **Automatic backup before importing** — current save copied to
  `Android/media/com.rottr.android/backups/`, keeping the last 3.
- **Hardware autoconfiguration** — GPU + RAM detection with
  High / Medium / Low profiles applied on first launch, plus an
  **Apply recommended** button on the Graphics page. Mali-G720 gets
  Medium: 960x432, Low preset, FSR1 on, Win-FG off (~30 FPS in a
  Baba Yaga area with PanVK).
- **Recommended-driver hint by GPU** — Mali without a custom driver
  suggests [PanVK faux123 universal v2.0.0](https://github.com/faux123/panvk-faux123-driver-ace/releases/tag/v2.0.0);
  Adreno points at the bundled Turnip path. Dismissible.
- **Export/import launcher settings**, **Share log**, a **mod importer
  shortcut**, an **update checker** for new fork releases, and fixes
  for clipped/overlapping Graphics/Options labels.

The earlier **v0.2.0-fork1** release (DLC fix, media folder, PT-BR
launcher on the v0.2.0 base) remains available.

## Companion app (open source, MIT)

- [**ROTTR Mod Importer**](https://github.com/Unknown15u/rottr-mod-importer) — separate open-source
  Android app (Kotlin, MIT) with its own repository and releases. Pick the `game` folder
  once (remembered between launches), pick one or more mods in
  ROTTR Mod Manager / TrRebootModTools format (`.7z`/`.zip`), and it
  generates the `bigfile._mod.<name>.000.000.tiger` + `.nfo` pair
  straight into the game folder on the phone — no PC needed. It lists
  installed mods, enables/disables and removes them, shows a real
  progress bar, keeps a disk-backed resource index so repeat installs
  are fast and memory stays low, and follows the phone language
  (PT-BR / English). Original game archives are never modified.
- The Python reference implementation of the same generation process
  lives in the importer repo under `tools/rottr_mod_install.py`.

## Install / migrate

> **Different signature:** the fork APK is signed with a different key
> than the original release, so it does **not** install over the
> original (and future original updates will not install over it).
> Switching builds means uninstalling first.
>
> **Protect your folders before uninstalling:** Android deletes the
> whole app-specific folder `Android/media/com.rottr.android` on
> uninstall — game files, mods and exported saves included. Before
> uninstalling either build: export your save and keep the zip safe,
> rename `Android/media/com.rottr.android` to e.g.
> `Android/media/rottr-keep` (instant, no copying), uninstall,
> install the other build without opening it, rename the folder
> back, then open the app. Saves live in private app storage, so
> uninstalling or clearing storage without an export loses progress.

1. Move your existing `game` (and `user`, to keep caches) folders to
   `Android/media/com.rottr.android/` if they are not there yet.
2. On Mali devices, download [PanVK faux123 universal v2.0.0](https://github.com/faux123/panvk-faux123-driver-ace/releases/tag/v2.0.0)
   (`panvk_faux123_universal_v2.0.0.adpkg.zip`) and import it as-is
   (do not unzip) in the launcher's driver manager — the System/Auto
   driver did not enter the game on Mali-G720. Adreno devices can keep
   using the bundled Turnip/System paths as upstream recommends.
3. Point the launcher at your own copy of the game (you must own the
   PC version; no game files are included) and launch.
4. Optional: install the [Mod Importer](https://github.com/Unknown15u/rottr-mod-importer/releases) APK and select
   `Android/media/com.rottr.android/game` in it.

Tested settings on Mali-G720: Low preset, 960x432 + FSR1, Win-FG off,
Motion Blur/Depth of Field off, PT-BR — about 30 FPS in a Baba Yaga
area.

## Credits

All credit for the port goes to Rinto02 and contributors. Mod package
generation follows arcusmaximus' TrRebootModTools. Happy to open PRs
upstream for any of these changes.
