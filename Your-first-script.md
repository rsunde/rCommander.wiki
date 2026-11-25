> **Tour** · about 15 minutes · you end up with a toolbar button that tidies a Downloads folder, with a form, a
> dry run, a progress bar and an undo.

<!-- TODO(menu cut): the second menu cut is in progress (no command in two menus besides the core basics). Check every menu path on this page against the menus once it lands. -->

Your Downloads folder is a crime scene. Installers from 2019, three copies of the same PDF, a file called
`final_FINAL_v2(1).zip`. We are not going to judge. We are going to write a script that sorts it into folders by
type, and only touches files older than a week, because the thing you downloaded five minutes ago is still evidence.

Scripts are JavaScript. They run inside the tray agent, not in your browser, so they keep running when you close the tab,
and every file operation they do is a normal rCommander job: queued, resumable, visible in the task panel, undoable.

## 1. Open the editor

Open **Tools ▸ Script editor** (or press **Ctrl+Shift+P** for the command palette and type *script editor*). You get an editor with completion for
everything under `rc.`. Type `rc.` and look around; the [rc reference](rc-reference) is the same list with more words.

## 2. The smallest script that does something

```js
rc.log('Hello from', rc.self, '— looking at', rc.source.dir)
```

**Ctrl+Enter** runs it. The task panel opens on a new job of kind *script*, and its console shows the line.
`rc.source.dir` is the folder of the pane you were in. Congratulations: you have written a program that knows where you
are. Most apps take years to get there.

## 3. Look before you leap

```js
const files = (await rc.list(rc.source.dir)).filter((e) => !e.isDir)
rc.log(files.length, 'files here')
for (const f of files.slice(0, 5)) rc.log(f.name, f.size, 'bytes')
```

`rc.list` is *async*: it asks the tray agent, so you `await` it. Every entry has `name`, `ext`, `size`, `mtime`, `isDir` and
a `path` that works on any of your machines.

## 4. The real thing

Replace everything with this, and save with **Ctrl+S**:

```js
// @name tidy-downloads
// @desc Sort files older than a few days into folders by type.
// @arg folder path "Folder to tidy"
// @arg olderThan number = 7 "Only files older than (days)"
// @toolbar Daily

const kinds = {
  Images: ['.jpg', '.jpeg', '.png', '.gif', '.webp', '.heic'],
  Documents: ['.pdf', '.docx', '.xlsx', '.txt', '.md'],
  Archives: ['.zip', '.7z', '.rar', '.tar', '.gz'],
  Installers: ['.exe', '.msi', '.deb', '.appimage'],
  Video: ['.mp4', '.mkv', '.mov'],
}
const kindOf = (ext) => Object.keys(kinds).find((k) => kinds[k].includes(ext.toLowerCase())) || 'Other'
// Tray agent times have seven decimals; JavaScript's Date wants three.
const when = (e) => (e.mtime ? Date.parse(e.mtime.replace(/(\.\d{3})\d+/, '$1')) : Date.now())

rc.steps(['Look', 'Sort'])
rc.step('Look')
const cutoff = Date.now() - rc.args.olderThan * 24 * 3600 * 1000
const old = (await rc.list(rc.args.folder)).filter((e) => !e.isDir && when(e) < cutoff)
rc.log(old.length, 'file(s) older than', rc.args.olderThan, 'days')

rc.step('Sort')
const groups = new Map()
for (const f of old) {
  const k = kindOf(f.ext)
  if (!groups.has(k)) groups.set(k, [])
  groups.get(k).push(f)
}
let done = 0
for (const [kind, files] of groups) {
  rc.status(`${kind}: ${files.length}`)
  const dest = rc.path.join(rc.args.folder, kind)
  if (!(await rc.exists(dest))) await rc.mkdir(dest)
  await rc.move(files, dest, { conflict: 'rename' })
  rc.progress(++done, groups.size)
}
rc.log(rc.dryRun ? 'Would have sorted' : 'Sorted', old.length, 'file(s) into', groups.size, 'folder(s).')
```

What just happened:

- The `// @` lines are [headers](Script-headers). `@arg` makes a form; `@toolbar Daily` puts a button on a toolbar
  called *Daily* (it appears the moment you save).
- `rc.steps` / `rc.step` / `rc.progress` / `rc.status` drive the checklist and the bar in the task panel. They are
  free: they do not count against any limit.
- `rc.move` with `conflict: 'rename'` turns a clash into `report (2).pdf` instead of an argument.

## 5. Dry run first. Always. It's free.

Click the new **tidy-downloads** button on the *Daily* toolbar. The form appears with the target pane's folder filled
in. Press **Alt+Enter** instead of Enter: that is a **dry run**. Every call that would change a file only plans and
logs what it would do; reading calls (`rc.list`, `rc.exists`) run for real, so the plan is honest. Read the console. If
it would move your tax return into *Other*, now is the time to be grateful.

## 6. Run it

Open the form again and press **Enter**. Watch the steps tick, the bar fill, and the files go.

## 7. Undo it (just to see)

Press **Ctrl+Z**. The whole script is one undo step: every move it made goes back, even if there were hundreds. Then
run it again, because the folder really did need it.

## Where next

- [Cookbook](Cookbook): the eight scripts that ship with rCommander, explained, plus recipes.
- [rc reference](rc-reference): every call and option.
- [How a script runs](How-a-script-runs): where the code runs, what the limits are for, and why your script can
  rename files on a machine on the other side of the house.
