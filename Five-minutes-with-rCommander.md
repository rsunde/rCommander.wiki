> **Tour** · five minutes · you end up with rCommander running, a copy done, a copy undone, and updates in hand.

## 1. Install it (one minute, mostly unzipping)

**Windows 10 / 11, the easy way:** download `rCommander-Setup.exe` and the zip from
[Releases](https://github.com/rsunde/rCommander/releases/latest) into one folder and double-click the exe. It shows
every step first, installs, and then helps you connect your other computers. It is new, so it is worth testing a bit,
but it should work fine. Windows may say "Windows protected your PC" (the exe is not signed): **More info**, then
**Run anyway**. If Smart App Control is on (Windows Security ▸ App & browser control), Windows blocks rCommander outright, with no **Run anyway**: it only lets signed programs through, and rCommander is not signed (a signing certificate costs more each year than rCommander ever will). Turning Smart App Control off is your call; on most Windows versions it cannot be turned back on without reinstalling Windows.

**By hand:** download the zip, unzip it, and in that folder run:

**Windows 10 / 11** (PowerShell as administrator):

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1 install
```

**Linux** (no setup program, and none needed at the moment; macOS is not supported yet). Linux is a full home, not a
guest room: the whole test suite runs there too, natively, on every change.

```bash
bash setup.sh install
```

The installer checks the download, offers to install the .NET 10 runtime if it is missing, sets rCommander to start
when you log in, and tells you where everything went. Everything it does is in the
[install and test guide](https://github.com/rsunde/rCommander/blob/main/docs/install-and-test-guide.md).

## 2. Open it

Go to <http://localhost:8223>. That is the tray agent on your own computer serving the app; nothing has left the house.

## 3. Make it feel like home

rCommander can take on the keys and look of the file manager your fingers already know: Total Commander, Midnight
Commander, Far, yazi, ranger, nnn, lf, vifm, Explorer, Directory Opus, VS Code. Pick yours in
**Settings ▸ Appearance ▸ Personality picker**. Press **F1** (or **?**) at any time to see every key of the
personality you are in. Everything also works with the mouse alone: there is a menu bar, a toolbar and a right-click
menu for all of it. When the window gets narrow, the bars stay on one line and tuck what does not fit behind a **»**.

The star after each pane's drive button makes the folder a **favourite**: click it for the favourites menu (Ctrl+D in
Total Commander keys), right-click to add or remove this folder. **Configure...** sorts them into groups.

## 4. Copy something

Open two panes side by side (most personalities start that way; otherwise the split buttons sit right after the last
tab). Mark a file in one, and press the copy key of your
personality (F5 in Total Commander style; F1 shows yours). The task panel shows the copy, its speed and what is
left. Close the browser if you like: the copy is a job in the tray agent and finishes anyway.

A phone, tablet or e-reader plugged into one of your computers shows up as a drive too, under its own name. Copying
to and from it, new folder, rename and delete work; there is no undo and no recycle bin on a device, so a delete there
is for good. Tried with one e-reader (a Supernote Nomad, on Linux) so far.

## 5. Change your mind

Press **Ctrl+Z**. The copy is gone again. Ctrl+Z works for moves, renames, deletes to the recycle bin, unpacked
archives and whole scripts, even when the files are on another computer.

## 6. Find it, wherever it is

The toolbar's **Search** button (or **Ctrl+Alt+F**; Alt+F7 in Total Commander keys) searches the index of every
machine at once, while you type, newest first. Words find names; chips narrow it to photos, this week, over 1 GB and
so on. A machine that cannot answer is named with the reason, not quietly skipped. **Enter** puts the results in a
pane, where they behave like any folder. Names and details only, not what is inside files. Not yet tried on real
machines.

## 7. Open a file in its own app

**Shift+Enter** (or right-click ▸ **Open with default app**) opens the file in whatever your computer uses for that type,
when you sit at that computer. A file from another machine opens over that machine's network share when one reaches
it, otherwise as a copy; the copy is kept for a while and **Tools ▸ Opened copies…** can copy your changes back.
From any other device the viewer and downloads work as before.

The viewer shows Word documents as real pages, with their margins, headers and footnotes, and LibreOffice and RTF
documents formatted on a white page. **Enter** on a document still opens it in its own app when there is one;
otherwise it opens in the viewer instead of downloading.

## 8. Put things where you want them

Panels such as the inspector, the task panel, the undo history and the script console can sit anywhere: drag one by
its header or tab to the left, right, top or bottom, onto another panel to share it as a tab, out as a floating
window, or into a pane as a tab. A highlight shows where it will land. **View ▸ Panels** shows or hides each one,
**Move panel to...** does it from the keyboard, F6 steps through the open ones, and a personality remembers the layout
(floating windows aside). Each machine also wears its own colour, the same on every machine you use; **View ▸ Machine colours** chooses how loudly.
A folder can keep its own look (list mode, thumbnail size, sort, columns): set it up, then
right-click an empty part of the list ▸ **Save this folder’s look…**. Leave the folder and your own settings come back.

## 9. Stay current (zero minutes)

When a new version is out, a chip appears in the top bar. Click it (or **Help ▸ Check for updates…**) to read what
changed since yours, then **Update**, or don't: nothing installs until you click. If the new version does not come up,
it rolls itself back. **Help ▸ What's new…** shows the notes again any time. With more than one computer, **Help ▸ About rCommander… ▸ System**
has **Update all**: every machine checks for the release first, shows when it last checked (**Check now** asks again),
and each one can be updated or rolled back on its own card. A machine that cannot be updated with a click says why and
gives the command to run. Your machines also tell each other when one has spotted a new release ("checked by
<machine> 12 min ago"); each still checks and verifies it itself before installing. Tested with two computers so far.

## Next

- Something wrong? [Fixing and reporting problems](Logs-reports-and-storage).
- Have another computer? [How it fits together](How-it-fits-together) explains the tray agents, LAN mode and the shared
  key in one picture each.
- Like automating things? [Your first script](Your-first-script).
- Want the mountains? [The Long Walk](The-Long-Walk).
