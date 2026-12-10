# Background Pad 0.1.1 for College Football 27

**The game keeps running while you use the computer.**

Normally, when you click away from College Football 27 to another window, the game stops taking your controller and
sits there waiting. With Background Pad installed, the game carries on and keeps taking your controller while another
window is in front, so you can read something, type, or work while a game plays out.

While the game really is in front, it changes nothing.

For the PC version, and you need the MMC Mod Manager, because that is what loads it.

**[Download the latest version](https://github.com/sdmart3/background-pad-releases/releases/latest)**

> **Status:** this has been tested in a real game. In a live game covered by another window, the game kept playing and
> the controller kept driving it. That test was on an October 2026 version of the game; nothing in this tool depends
> on the game's version, but the live test has not been repeated on a newer one. It changes no game files and no save
> data. This is its first release, so save your game before you first try it.

## What's in the download

```
Plugins\BackgroundPadPlugin.dll     what the Mod Manager loads
Plugins\BackgroundPad\              Background Pad itself, its settings and this README
README.md                           this file
BUILD.txt                           versions and checksums of everything in the zip
```

## Install
1. Close the game and the Mod Manager.
2. Find your Mod Manager folder: the one with **`MMCModManager.exe`** in it. Open the **`Plugins`** folder inside it.
   If there is no `Plugins` folder, make one.
3. From this download, copy **both** of these into that `Plugins` folder:
   - the file `BackgroundPadPlugin.dll`
   - the whole folder `BackgroundPad`
4. Leave anything else already in `Plugins` alone. Background Pad does not replace other plugins and does not mind
   them being there.
5. Start the Mod Manager and launch the game from it.

Nothing to import and nothing to switch on. There is no mod file, so it does not take a slot and does not clash with
the mods you already use.

Give it about 20 seconds after the game starts before you expect it to be working.

## Did it work?

Open `Plugins\BackgroundPad\backgroundpad.log`. Near the top you should see:

- `settings: enabled=1 method=combo ...`
- a line naming the game's own window, ending `real foreground is the game`

Then play a game, click to another window for a few seconds, and click back. In the log, the `swallowed ...` counters
will have gone up. That is the tool doing its job.

If the game still stops when you click away, see **Settings** below, and keep the log.

## Good to know

- **What you type goes to the window you are using.** That is the point, and it is normal. While another window is in
  front, the game does not read your keyboard or mouse, so you can type in your other window without it reaching the
  game. Click back on the game and the keyboard and mouse work in it as usual.
- **Your controller still drives the game.** Controllers are left alone, so the game keeps taking the controller the
  whole time.
- **It does not touch your save or your dynasty**, and changes no game files. What it changes is how the game reacts
  to being clicked away from, and it stops the game reading the keyboard and mouse while you are in another window.
- **The game keeps running at full speed in the background.** It is still playing, so it still uses your graphics
  card. This is not a way to pause a game.
- **A game update should not break it.** Nothing in the standard setting depends on the game's version. Two optional
  settings do; both are off unless you turn them on, and if a game update moves them they stay off and say so in the
  log.
- Alt-Tab, clicking another window, and clicking back all work as usual.

## Settings

`Plugins\BackgroundPad\backgroundpad.ini`. Open it in Notepad, change a line, save it, and start the game again: it
is read once when the game loads it. Every setting is explained in the file, and the defaults are the ones that were
checked.

- `enabled = 0` switches the whole thing off without uninstalling anything.
- If the game still stops when you click away, try `retop = 1` first.
- `gameinput_patch = 1` is a last resort: unlike the rest, it changes the running game's code. Only try it if
  `retop = 1` did not help, and change one setting at a time so the log tells you which one did it.

## Remove it

Close the game and the Mod Manager, then delete `BackgroundPadPlugin.dll` and the `BackgroundPad` folder from the
Mod Manager's `Plugins` folder. Nothing else is left behind.

## Logs

Both are in `Plugins\BackgroundPad\`:

- `plugin.log` â€” whether it found the game and loaded Background Pad into it.
- `backgroundpad.log` â€” what Background Pad did once it was in.

They record the game's own window, file paths on your PC, and whether something else was in front of the game. They
do **not** record the names of your other programs or windows. If something is not working, the second file is the
one worth sending.
