> **Recipes** · scripts that ship with rCommander, and how to make them yours.

<!-- TODO(menu cut): the second menu cut is in progress (no command in two menus besides the core basics). Check every menu path on this page against the menus once it lands. -->

Eight scripts come built in. Find them in the script picker and the palette under **Built-in scripts**, or put them on
a toolbar. Each one asks for its options in a form, works on the marked items (else the cursor folder, else the pane's
folder) and **does a proper dry run** (Alt+Enter on the form), so you can see the plan before anything moves.
To change one, open it in the editor and choose **Copy to my scripts**: your copy takes over, and deleting it brings
the original back.

| Script | What it does | Good for |
|---|---|---|
| **backup-dated** | Copies a folder to `<target>/<name> yyyy-mm-dd` (optionally with the time), then writes a checksum file inside the backup and verifies it | "Did my backup actually work?" Yes, and here is the proof |
| **photos-by-date** | Sorts photos into `yyyy/mm` folders by the date the camera says it took them, else the file's modified date | The 14 000 photos called `IMG_xxxx.jpg` |
| **convert-videos** | Converts a folder's videos to MP4 (H.264 by default, or H.265, or a lossless remux); originals go to the trash only after their output checked out | Making old MKVs play on the TV |
| **flatten** | Moves every file from the subfolders up into the folder, renaming clashes, then trashes the emptied subfolders | The download that came as 40 nested folders of one file each |
| **group-by-extension** | One subfolder per extension (`jpg/`, `pdf/`…); the inverse of flatten | Sorting a dump into something browsable |
| **verify-and-extract** | Verifies every checksum file in a folder, then extracts only the archives whose checksums passed | Big downloads split into parts with a `.sfv` or `.md5` |
| **dedupe-keep-newest** | Finds files with identical content (1 MiB and up by default) and trashes all but the newest of each group | Getting back the space three copies of the same backup took |
| **compress-each** | Compresses each subfolder, or each marked folder, into its own archive (zip, tar.gz, tar.zst, tar) | Archiving a year of projects, one zip each |

All of them change files through normal jobs, so **Ctrl+Z** undoes a whole run.

## Recipe: run one on a schedule of "whenever files arrive"

1. **Tools ▸ Folder watches…**
2. Add a watch on the folder (for example your camera import folder), pick the script (**photos-by-date**), set the
   quiet time (how long nothing must change before it runs, default 30 s).
3. Save. From now on the tray agent runs it by itself, browser open or not.

## Recipe: put one on a toolbar

1. **View ▸ Toolbars ▸ Customize…**
2. Create a toolbar (or pick one), add a button and choose the script.
3. Optional: give the button preset values so it runs without the form (Shift+click still opens the form).

## Recipe: make your own from a built-in

1. Open the built-in in the **Script editor**, choose **Copy to my scripts**.
2. Change what you like: the `@arg` defaults are the easiest start (say, `dedupe-keep-newest` with `minSize` 100 MiB).
3. **Ctrl+S**. Your version is now the one the palette, keys and toolbars run.

Want a recipe for tidying Downloads by type and age? That one is the [first-script tour](Your-first-script).
Have a script worth sharing? Post it in [Show and tell](https://github.com/rsunde/rCommander/discussions/categories/show-and-tell).

Related: [rc reference](rc-reference) · [Script headers](Script-headers) · [How a script runs](How-a-script-runs)
