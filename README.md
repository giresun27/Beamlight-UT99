# Beamlight for UT99

[**Download Beamlight 0.2.2 for Windows x64**](https://raw.githubusercontent.com/giresun27/Beamlight-UT99/main/downloads/Beamlight-UT99-v0.2.2-win-x64.zip) · [Get UT99 from OldUnreal](https://www.oldunreal.com/downloads/unrealtournament/full-game-installers/) · [Previous preview](https://github.com/giresun27/Beamlight-UT99/releases/tag/v0.1.0)

One OpenGL preset for Unreal Tournament (1999). Set up a clean profile or bring your controls across from your own UT99. Both options create a separate game copy and select **Preset 5**.

## Start playing

1. Close UT99. Extract the ZIP to a new folder in Downloads and double-click `Beamlight.exe`.
2. Select **Set up Preset 5** for the game's default controls. Choose **Import my UT** to retain your bindings, player name, sensitivity and field of view.
3. Select `System\UnrealTournament.exe` in a trusted local installation. Review the destination, file count and disk space before confirming.
4. Choose **Play Preset 5**. Check your controls, player name and server requirements before joining a match.

The launcher targets 64-bit Windows 10 and 11 with .NET Framework 4.8 and the 469f Windows x64 game. Use a standard local NTFS installation with OpenGL support. Leave enough space for another copy of the game. The ZIP contains the launcher and its guide. Get the game and any server-specific mods separately.

## What's new

- **Windows administrator accounts.** If Windows starts Beamlight with elevated rights, Beamlight opens a limited copy under the same account before setup, import, play or updates. Your existing game copy stays available. A normal launch goes straight to the dashboard.
- If an earlier launcher blocks the update, **download the ZIP above once**. Use a fresh folder. If Windows forces this file to run as administrator, check the Compatibility tab of its properties. Keep Windows security settings enabled.
- A single Preset 5 profile with OpenGL, a requested 465 FPS limit, raw mouse input, low detail and reduced effects. The preset also sets movement, player models and the active InstaGib+ crosshair in the copy.
- Two setup paths. Import keeps normal key bindings. Recognized legacy preset switches on keys 1–5 become weapon keys. Custom scripts, launch arguments and demos stay with the original installation.
- Local IG+ compatibility checks. If a matching pair of IG+ files is already installed or cached, setup can reuse it. When a supported local dot texture is unavailable, the profile uses built-in IG+ crosshair layers. Servers and mods can change how these settings appear.
- Manual update checks that verify a signed release record, file size and SHA-256 before saving a new ZIP.

## FirstBeam

FirstBeam prepares two beam textures using temporary IG+ crosshair slots. It is optional and requires a verified combination of game, renderer, IG+ packages and settings. If unavailable, you can still play Preset 5. Use **Turn off** before launching to skip it.

Keep Beamlight open until UT99 exits. Avoid saving or switching crosshair presets with FirstBeam active. After an interrupted session, reopen Beamlight and review the recovery prompt. If you have intentionally changed either slot, cancel and keep the recovery files together with the affected profile.

## Updates and rollback

Select **Check for updates** to check this repository. Confirm a newer download, unzip it into a new folder, close the old launcher and open the new executable. If you used 0.1.0, complete any pending recovery before switching.

**Open folder** locates the game copy under `%LOCALAPPDATA%\Beamlight\OpenGL\Games`. To go back, let the session finish and open your original installation. Save new binds and recordings from the copy before removing it.

## Download verification

The Windows executable does not have a publisher certificate. For the first download, compare the SHA-256 of `Beamlight-UT99-v0.2.2-win-x64.zip` with the value below. The in-app update check verifies the project's signed release record. Offline play remains available when the update service is unavailable.

```text
c0ad54bb116e85511bb03917eab8b95c7dddf56b8253a50a812fe70266c8300b
```

Only import a game you trust. It may include executable code and mods. Beamlight does not install a driver or change your power plan. Frame times, FPS and compatibility with individual servers vary by system and game build.
