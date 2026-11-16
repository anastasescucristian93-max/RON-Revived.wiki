**[Download the latest version](https://github.com/anastasescucristian93-max/RON-Revived/releases/latest)**

The mod sits next to the game. Nothing in the game's own folders is overwritten, so a Steam update or "Verify integrity of game files" never breaks your installation, and removing the files gives you the original game back.

1. Download `RON_Revived-<version>.zip` and extract all of it (right-click, Extract All). Do not run it from inside the zip.
2. Close the game, then double-click `install.bat`. It finds the game through Steam; if it cannot, it asks for the folder with `riseofnations.exe`.
3. Start the game as usual from Steam. The mod loads by itself.

To update, install the new version the same way over the old one: your `ron_camera.ini` is kept, and the new defaults go next to it as `ron_camera.default.ini`. The installer keeps a copy of any game file it replaces and lists what it installed in `RON_Revived_files.txt`. It refuses to run while the game is open, or when another mod already uses `winmm.dll`: only one such mod can be installed at a time.

**Updates from the launcher.** When a new version is out, the game's launcher shows it over its picture, with how much there is to download and an **Update** button. It downloads only the parts of the pack that changed, checks that they arrived whole, installs them the same way `install.bat` does and starts the game again. Without internet, or with no new version, nothing shows (`check=0` under `[update]` turns it off).

### Extras

The pack's zip holds only what every player needs (about 35 MB). Optional content, such as the **nation music** (54 tracks, about 220 MB), comes from the **Extras** tray on the launcher's left edge: it looks like the front of a CD drive, with a light, how many extras you have of how many there are (for example 1/3) and a red badge with the news. Click it and the tray slides out from behind the launcher. Each extra has one button: **Download**, **Installed** (it says **Remove** under the mouse), **Update** when a newer version is out, and the download's progress (**Cancel** under the mouse). Every download is checked before it is installed; installed extras stay through updates of the pack, and the launcher's Update updates only the extras you have (`tray=0` under `[extras]` hides the tray).

Under the extras sits a row for the **Community Balance Patch (CBP)**, a separate mod by other authors on the Steam Workshop that runs together with RON Revived. It is not part of the pack and the launcher does not download it: the row's button opens CBP's Workshop page in Steam, where you subscribe, and you turn it on in the game's **Mods** menu. The button shows where you are: **Get it** (not on your PC), **Subscribed** with "Turn it on in Mods" (downloaded, turned off in the game), **Active** (on).

By hand: copy everything inside the zip's `game` folder into the game folder (in Steam, right-click the game, **Manage** → **Browse local files**) and merge the folders.

**How it works.** Windows loads `winmm.dll` from the game folder before its own copy. The mod's version forwards everything to the real one and adds its changes in memory while the game runs. New pictures and data are read from `mod_override` in place of the game's files. If the game is updated to a version the mod does not know, the mod switches itself off and the game runs normally.

### Uninstall

Double-click `uninstall.bat`. It removes every file the installer put in (the list in `RON_Revived_files.txt`) and the logs, and puts back the game files it had replaced.

### If something goes wrong

The mod writes what it did to `ron_camera.log` in the game folder, including any part it switched off; each game starts a new log, and the one before is kept as `ron_camera.old.log`. Send it along with a bug report. When the game starts, the mod checks the game version and every place it changes: if a game update changes something, only the affected part turns itself off and the rest keeps working. Some antivirus programs flag game mods that use `winmm.dll` by mistake; add the game folder to the exceptions if that happens.

**Crash reports.** If the game crashes, a panel opens: "Rise of Nations closed because of an error". Write what you were doing (optional), and your Discord name if you want to be asked more, then press **Send report**; the report goes to the RON Revived Discord, where the cause can be found and fixed. It holds where the game failed, the end of the mod's log, your Windows version and memory and a small memory dump of the game (a check box leaves it out); your Windows user name is taken out first, and **See the report** shows the text before you send it. The reports stay in the game's `crash` folder (the newest ten). `crash_reports=0` under `[debug]` turns it off.

**Slow late in big matches on a laptop?** If it has two graphics cards, check that Windows runs the game on the fast one (Settings → System → Display → Graphics → Rise of Nations → High performance). On the integrated card the game can be several times slower.
