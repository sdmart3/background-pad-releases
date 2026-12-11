# Changelog

## 0.1.2

Text and packaging only. The program itself is unchanged: both DLLs are byte for byte the ones 0.1.1 shipped, so
both logs still name version 0.1.1. If 0.1.1 is working for you, there is no reason to update.

- The live test has been repeated on the December 2026 version of the game, so the README no longer says it was last
  checked on an October one.
- The zip's internal paths used backslashes. Windows read them fine, but the ZIP spec says forward slash, so `unzip`
  on Linux and macOS warned and some extractors made one flat file per path.

## 0.1.1

First release.

- **The game keeps running while you use the computer.** Click another window and your game carries on, still taking
  your controller, instead of stopping and waiting.
- While another window is in front, the game cannot read your keyboard or mouse, so what you type goes to the window
  you are actually using. Your controller still drives the game.
- Keeps working after a game update: nothing in it depends on the game's version.
- Changes no game files and touches no save. There is no `.fbmod` and nothing to import.
