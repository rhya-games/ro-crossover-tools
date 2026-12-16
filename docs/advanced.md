# Advanced use

For people comfortable with Terminal. Players only need the [README](../README.md).

> **uaRO:** since the 13 December 2026 patch, uaRO did not start in CrossOver 26.3.0 on the
> one Mac we checked. This fix does not solve that, and we know of no CrossOver fix yet.

## What the tools do

- **The Gepard fix.** Cures `Gepard::T Code: 3::110::12`, which appears right after a map loads:

      GS 3.0 :: <build>
      Gepard::T Code: 3::110::12

  It is a bug in Wine (the part of CrossOver that runs Windows programs), not a Gepard bug and
  not a broken install. The fix is on the Wine side and does not touch the anti-cheat. It works for
  any Ragnarok Online client that uses Gepard Shield 3.0. Ready-made for CrossOver 26.3.0; on
  another version the installer tells you whether you need it and how to build one
  ([details](fix.md#other-crossover-versions-or-other-wine-runtimes)).
- **Play.** Starts the game after offering to close leftover Wine processes that can freeze CrossOver.
- **Backup.** Copies your save data (character settings, hotkeys) to a safe place, and does it
  automatically before the extras that change it.
- **Optional extras.** Window size that fits your screen, Mac keyboard settings, launcher icons in
  CrossOver, and, for the uaRO server, AzzyAI and a fix for the first-run setup window.

## Install with Terminal

1. [Download the ZIP](https://github.com/rhya-games/ro-crossover-tools/archive/refs/heads/main.zip)
   and unzip it.
2. Open Terminal (press `Cmd + Space`, type `Terminal`, press Return), then paste this and
   press Return:

       cd ~/Downloads/ro-crossover-tools-main

   That assumes the folder is in Downloads. If it is somewhere else, type `cd ` (with a
   space), drag the folder from Finder into the Terminal window, and press Return.
3. Run the installer, either by itself or **with** the
   [optional extras](#commands). Pick one:

       bash install.sh

       bash install.sh extras

   If CrossOver is open, it asks to quit it; type `y`. On a new uaRO install it also offers to
   fix the game's setup window ([why](uaro.md#new-installs-the-opensetup-patch)); type
   `y`. It ends by checking that the fix works; you want "the fix is installed and
   working". If it says STOP, read the message. If you see "permission denied", keep `bash`
   at the front of the command.

## Commands

Run these as `bash install.sh <command>` from the downloaded folder. The menu number is the
same action in `Start Here.command`.

| command | what it does | menu |
|---|---|---|
| `check` | is the fix installed and working? | |
| `play` | offers to close leftover Wine processes, then starts the game | `3` |
| `open` (`open savedata`, `open bottle`) | shows the game folder in Finder | `5` |
| `backup` (`backup restore`) | copies your save data to `~/Documents/RO Backups`, or puts the newest copy back | `6` |
| `doctor` | copies a [setup report](troubleshooting.md#asking-for-help-the-doctor-report) to paste when asking for help | `7` |
| `uninstall` (`uninstall fix`) | puts everything back as it was, or removes only the Wine fix | `8` |
| `setup` | uaRO: patches [`setup.exe`](uaro.md#new-installs-the-opensetup-patch) | |
| `extras` (`extras undo`) | adds or removes every extra below; `extras` also installs the fix | `2` |
| `window` (`window undo`) | [fits the game window](extras.md#optional-fitting-the-game-window-how-it-works) to your screen; quit the game first | `4` |
| `keys on` (`keys off`) | [Mac keyboard settings](extras.md#optional-mac-keyboard-settings-how-it-works) | `4` |
| `launchers` (`launchers remove`) | [CrossOver launcher icons](extras.md#optional-crossover-launcher-icons-how-it-works) | `4` |
| `azzyai` (`azzyai undo`) | uaRO: [AzzyAI](uaro.md#optional-azzyai-how-it-works) | `4` |

To use the tools with another server, see [uaRO](uaro.md#using-the-tools-with-another-server).

## After a CrossOver update

An update removes the fix. Run `bash install.sh` again. If it says there is no ready-made
fix for your new version, it first tests whether that version still has the bug. If it does,
build one with `bash fix/build-dll.sh <your CrossOver version>` (needs `brew install mingw-w64 bison`
once) and run `bash install.sh` again
([details](fix.md#other-crossover-versions-or-other-wine-runtimes)).

## How to verify this

This fix replaces a file inside CrossOver, so check it before you trust it. Run these from
the folder you downloaded.

1. **Read the change.** It is one line of Wine source:

       cat fix/wow64win-rawinput-devicelist.patch

2. **Check the shipped files.** Each line should end in `OK`:

       (cd fix && shasum -a 256 -c SHA256SUMS)

   This shows the files match the list in this repository. It does not show they were built
   from the patch.
3. **Build the DLL yourself** instead of using the shipped one. This needs
   `brew install mingw-w64 bison`, and works in a copy because it overwrites the DLL in `fix/`:

       cp -R . ~/ro-verify
       bash ~/ro-verify/fix/build-dll.sh 26.3.0

   Your build may not match the shipped checksum byte for byte. To use yours, run
   `bash ~/ro-verify/install.sh`; if it reports a checksum mismatch, replace the old line for
   that DLL in `~/ro-verify/fix/SHA256SUMS` with the checksum the build printed.
4. **Know what is downloaded.** `build-dll.sh` gets the CrossOver source from
   `media.codeweavers.com`, and the optional AzzyAI extra gets the latest release from
   `github.com/RagnaJDC/AzzyAI-Pre-Renewal`. The CrossOver source is not checked against a
   checksum. The AzzyAI zip is compared with the SHA-256 that GitHub lists for it, and is not
   installed if they differ or if GitHub lists none. That catches a damaged or swapped
   download, not a release that was harmful when its author uploaded it. A zip you supply
   yourself with `AZZYAI_ZIP` is not checked.
5. **Undo it** at any time:

       bash install.sh uninstall

## What each file is

| path | what it is |
|---|---|
| `install.sh` | the command behind everything above; `-y` answers yes to its questions |
| `Start Here.command` | double-click menu that runs `install.sh` |
| `lib/` | the shell code behind `install.sh`: `core.sh` (helpers), `fix.sh`, `extras.sh`, `game.sh`, `uaro.sh`, `backup.sh`, `doctor.sh` |
| `profiles/uaro/` | uaRO settings (`profile.conf`) and its `setup.exe` patcher |
| `fix/` | the Wine fix: ready-made DLLs, `SHA256SUMS`, `build-dll.sh`, the source patch, the bug probe, and `SKILL.md` for AI assistants |
| `tests/smoke.sh` | tests against a fake CrossOver (`bash tests/smoke.sh`) |
| `docs/` | these pages |
| `LICENSE` | MIT license for the scripts and documents (not the Wine DLL or patch) |
| `NOTICE` | license and build information for the shipped Wine DLL; third-party notes |

The ready-made DLL matches **CrossOver 26.3.0 only**. Nothing here changes or bypasses the
anti-cheat; the fix is on the Wine side.

## More

- [docs/fix.md](fix.md): the technical cause, affected versions, checks, building for other versions
- [docs/extras.md](extras.md): how the window, keyboard and launcher extras work
- [docs/uaro.md](uaro.md): uaRO-specific extras and using another server
- [docs/troubleshooting.md](troubleshooting.md): common problems and keyboard tips
- [LICENSE](../LICENSE): MIT, for the scripts and documents
- [NOTICE](../NOTICE): license and build information for the shipped Wine file
