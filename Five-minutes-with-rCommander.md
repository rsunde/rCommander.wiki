> **Tour** · five minutes · you end up with rCommander running, a copy done, a copy undone, and updates in hand.

## 1. Install it (one minute, mostly unzipping)

Download the zip from [Releases](https://github.com/rsunde/rCommander/releases/latest), unzip it, and in that folder run:

**Windows 10 / 11** (PowerShell as administrator):

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 install
```

**Linux:**

```bash
bash setup.sh install
```

The installer checks the download, offers to install the .NET 10 runtime if it is missing, sets rCommander to start
when you log in, and tells you where everything went. Everything it does is in the
[install and test guide](https://github.com/rsunde/rCommander/blob/main/docs/install-and-test-guide.md).

## 2. Open it

Go to <http://localhost:8223>. That is the agent on your own computer serving the app; nothing has left the house.

## 3. Make it feel like home

rCommander can take on the keys and look of the file manager your fingers already know: Total Commander, Midnight
Commander, Far, yazi, ranger, nnn, lf, vifm, Explorer, Directory Opus, VS Code. Pick yours in
**Settings ▸ Appearance ▸ Personality picker**. Press **F1** (or **?**) at any time to see every key of the
personality you are in. Everything also works with the mouse alone: there is a menu bar, a toolbar and a right-click
menu for all of it.

## 4. Copy something

Open two panes side by side (most personalities start that way). Mark a file in one, and press the copy key of your
personality (F5 in Total Commander style; F1 shows yours). The task panel shows the copy, its speed and what is
left. Close the browser if you like: the copy is a job in the agent and finishes anyway.

## 5. Change your mind

Press **Ctrl+Z**. The copy is gone again. Ctrl+Z works for moves, renames, deletes to the recycle bin, unpacked
archives and whole scripts, even when the files are on another computer.

## 6. Stay current (zero minutes)

When a new version is out, a chip appears in the top bar. Click it (or **Help ▸ Check for updates…**) to read what
changed since yours, then **Update**, or don't: nothing installs until you click. If the new version does not come up,
it rolls itself back. **Help ▸ What's new…** shows the notes again any time.

## Next

- Have another computer? [How it fits together](How-it-fits-together) explains the agents, LAN mode and the shared
  key in one picture each.
- Like automating things? [Your first script](Your-first-script).
- Want the mountains? [The Long Walk](The-Long-Walk).
