# Fork notes — v0.2.0 + quality-of-life changes

This fork of [Rinto02/rise-of-the-tomb-raider-android-aot](https://github.com/Rinto02/rise-of-the-tomb-raider-android-aot)
(MIT) packages a few changes tested on a POCO X7 Pro (Mali-G720 MC7,
Dimensity 8400, Android 15) plus a companion mod importer app.
The game code itself is unchanged in this commit; the changes below are
in the release APK, and the companion tools are open source in this repo.

## What is different in the release APK

- **DLC answer fix** — the Steam shim's `BIsDlcInstalled` answers 1
  instead of 0. With a save made inside DLC content, the stock build
  warns that DLC is missing and rolls the save back even when the DLC
  files are present in the game copy; with this answer the save loads
  at the exact DLC point.
- **Game folder in `Android/media`** — the launcher and native
  fallbacks use `Android/media/com.rottr.android/game` (with `user`
  next to it) instead of `Android/data/com.rottr.android/files/`.
  That location is reachable by file managers and companion apps
  without Shizuku/root. Saves stay in private app storage.
- **Automatic PT-BR launcher** — 167 launcher strings translated in a
  `pt` locale (plus localized fallback label images). Portuguese
  phones get PT-BR automatically; other languages keep English/German.

## Companion tools (open source, MIT)

- [**ROTTR Mod Importer**](https://github.com/Unknown15u/rottr-mod-importer) — separate open-source
  Android app (Kotlin, MIT) with its own repository and releases. Pick the `game` folder
  once (remembered between launches), pick one or more outfit mods in
  ROTTR Mod Manager / TrRebootModTools format (`.7z`/`.zip`), and it
  generates the `bigfile._mod.<name>.000.000.tiger` + `.nfo` pair
  straight into the game folder on the phone — no PC needed. It lists
  installed mods, removes them, shows a real progress bar, keeps a
  disk-backed resource index so repeat installs are fast and memory
  stays low, and follows the phone language (PT-BR / English).
  Original game archives are never modified.
- The Python reference implementation of the same generation process
  lives in the importer repo under `tools/rottr_mod_install.py`.

## Install / migrate

> **Different signature:** the fork APK is signed with a different key
> than the original release, so it does **not** install over the
> original (and future original updates will not install over it).
> Back up first: uninstalling or clearing app storage deletes the
> save, settings, imported driver and caches, because saves live in
> private app storage.

1. Move your existing `game` (and `user`, to keep caches) folders to
   `Android/media/com.rottr.android/` if they are not there yet.
   Keep a copy of your save export somewhere safe.
2. Uninstall the original app (only after the folders above are safe
   outside its private storage), then install the fork APK.
3. On Mali devices, download [PanVK faux123 universal v2.0.0](https://github.com/faux123/panvk-faux123-driver-ace/releases/tag/v2.0.0)
   (`panvk_faux123_universal_v2.0.0.adpkg.zip`) and import it as-is
   (do not unzip) in the launcher's driver manager — the System/Auto
   driver did not enter the game on Mali-G720. Adreno devices can keep
   using the bundled Turnip/System paths as upstream recommends.
4. Point the launcher at your own copy of the game (you must own the
   PC version; no game files are included) and launch.
5. Optional: install the [Mod Importer](https://github.com/Unknown15u/rottr-mod-importer/releases) APK and select
   `Android/media/com.rottr.android/game` in it.

Tested settings on Mali-G720: Low preset, 960x448 + FSR1, Win-FG off,
Motion Blur/Depth of Field off, PT-BR — about 30 FPS in a Baba Yaga
area; 1280x576 without upscaling is 16-32 FPS depending on the scene.

## Credits

All credit for the port goes to Rinto02 and contributors. Mod package
generation follows arcusmaximus' TrRebootModTools. Happy to open PRs
upstream for any of these changes.
