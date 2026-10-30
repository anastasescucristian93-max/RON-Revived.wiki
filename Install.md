**[Download the latest version](https://github.com/anastasescucristian93-max/RON-Revived/releases/latest)**

The mod sits next to the game. Nothing in the game's own folders is overwritten, so a Steam update or "Verify integrity of game files" never breaks your installation, and removing the files gives you the original game back.

1. Download `RON_Revived-<version>.zip` and extract all of it (right-click, Extract All). Do not run it from inside the zip.
2. Close the game, then double-click `install.bat`. It finds the game through Steam; if it cannot, it asks for the folder with `riseofnations.exe`.
3. Start the game as usual from Steam. The mod loads by itself.

To update, install the new version the same way over the old one: your `ron_camera.ini` is kept, and the new defaults go next to it as `ron_camera.default.ini`. The installer keeps a copy of any game file it replaces and lists what it installed in `RON_Revived_files.txt`. It refuses to run while the game is open, or when another mod already uses `winmm.dll`: only one such mod can be installed at a time.

By hand: copy everything inside the zip's `game` folder into the game folder (in Steam, right-click the game, **Manage** → **Browse local files**) and merge the folders.

**How it works.** Windows loads `winmm.dll` from the game folder before its own copy. The mod's version forwards everything to the real one and adds its changes in memory while the game runs. New pictures and data are read from `mod_override` in place of the game's files. If the game is updated to a version the mod does not know, the mod switches itself off and the game runs normally.

### Uninstall

Double-click `uninstall.bat`. It removes every file the installer put in (the list in `RON_Revived_files.txt`) and the logs, and puts back the game files it had replaced.

### If something goes wrong

The mod writes what it did to `ron_camera.log` in the game folder, including any part it switched off; each game starts a new log, and the one before is kept as `ron_camera.old.log`. Send it along with a bug report. When the game starts, the mod checks the game version and every place it changes: if a game update changes something, only the affected part turns itself off and the rest keeps working. Some antivirus programs flag game mods that use `winmm.dll` by mistake; add the game folder to the exceptions if that happens.
