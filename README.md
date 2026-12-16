# Ragnarok Online tools for CrossOver (macOS)

> **uaRO players:** since the 13 December 2026 patch, uaRO did not start in CrossOver 26.3.0
> on the Mac we checked. These tools do not fix that, and we know of no CrossOver fix yet.

For playing Ragnarok Online on a Mac with [CrossOver](https://www.codeweavers.com/crossover).
They fix the error `Gepard::T Code: 3::110::12`, which appears right after a map loads. The
fix changes CrossOver, not the game's anti-cheat. It does this by replacing one CrossOver file
with a ready-built copy; you can [check it or build your own](docs/advanced.md#how-to-verify-this).

## Install

**First, install the game in CrossOver.**

1. [Download the ZIP](https://github.com/rhya-games/ro-crossover-tools/archive/refs/heads/main.zip)
   and unzip it (Safari does this for you).
2. Double-click `Start Here.command`. ([macOS blocked it?](docs/troubleshooting.md#macos-says-it-cannot-verify-start-herecommand))
3. Type `1` and press Return. If it asks to quit CrossOver, close programs or fix `setup.exe`, type `y`.
4. Wait for "the fix is installed and working". If it says STOP, read the message.

**About `setup.exe` (uaRO):** fixing it edits that game file. A backup is kept and Uninstall
puts it back. Check that your server's rules allow this. [What changes](docs/uaro.md#new-installs-the-opensetup-patch).

## Play

Open CrossOver, start the game and load a map.

**Game won't start after a crash?** Double-click `Start Here.command` and choose `3`. Type `y` if it asks to close programs.

## Uninstall

Double-click `Start Here.command` and choose `8`. It asks first, puts everything back as it
was and keeps your save-data backups.

## Optional extras

You don't need these for the fix.

**Want all of them?** Quit the game, double-click `Start Here.command` and choose `2`. It
installs the fix and all four extras.

**Want only some?** Choose `4`, then pick a number:

| what you get | turn on | undo |
|---|---|---|
| **Bigger window:** fits the game to your screen. Quit the game first. | `1` | `2` |
| **Mac keyboard:** Option works as the game's Alt key, so menu shortcuts work. Command stays Command. | `3` | `4` |
| **AzzyAI** (uaRO only): smarter homunculus and mercenary behavior. Made by someone else; it asks before downloading. | `6` | `7` |
| **Shortcuts in CrossOver:** icons for the game, patcher, settings and AzzyAI. | `8` | `9` |

## If something goes wrong

- **The 3::110 error still appears:** close and reopen CrossOver, then start the game again.
- **"No permission to change files inside CrossOver.app":** open System Settings, Privacy &
  Security, App Management, turn on Terminal, then quit and reopen Terminal.
- **"setup.exe has encountered a serious problem" (uaRO):** choose `1` again and type `y`
  when it offers to fix `setup.exe`.
- **After a CrossOver update:** the fix is removed. Choose `1` again. If it says there is no
  ready-made fix for your version, see [Advanced](docs/advanced.md#after-a-crossover-update).
- **You need help:** choose `7`. It copies a short report, without your user name, to paste
  where you ask.

## Good to know

- **Cmd+Tab in full screen gives a black screen.** Use windowed mode.
- **F1-F12 change brightness or volume:** in the game's shortcut settings, move your skill bar
  to the number keys. [More keyboard tips](docs/troubleshooting.md#keyboard-tips).
- **Game menu shortcuts use Option, not Command.** Turn this on in menu `4`, then `3`.
- **Back up your settings:** menu item `6`.

## Advanced

[Terminal commands, checking the fix is safe, other CrossOver versions and how it works](docs/advanced.md).
