> **Reference** · everything `rc` can do. For the gentle version, take the [tour](Your-first-script).

Every script gets one frozen global, `rc`, plus the error class `RcError`. Calls marked *async* return a promise:
`await` them. Anything that touches files runs as a **job on the machine that holds the files**, so a script on your
desktop can rename things on the home server without caring where it is.

**Paths** are machine-qualified text: a bare path (`D:\Photos`, `/srv/media`) is this machine;
`home-server:/srv/media` is the machine named *home-server*; `local:/tmp/x` is explicit about this one.
A single letter before the colon is always a Windows drive letter, never a machine. Every call that takes a path also
takes an **entry** (below).

**Dry run** (`rc.dryRun` is `true`): calls that change files only plan and log what they would do; calls that read run
for real.

## Entries

What `rc.marked()`, `rc.list()`, `rc.stat()` and the verbs return.

| Field | Type | Meaning |
|---|---|---|
| `path` | string | Machine-qualified path (bare on this machine) |
| `machine` | string | The machine's display name |
| `machineId` | string | The tray agent's id |
| `localPath` | string | The path as that machine sees it |
| `dir` | string | Machine-qualified containing folder |
| `name` / `stem` / `ext` | string | `photo.jpg` / `photo` / `.jpg` |
| `size` | number \| null | Bytes; null for folders |
| `mtime` | string \| null | Modified time, ISO 8601 |
| `isDir` | boolean \| null | Folder or file |

`rc.walk()` adds `rel`: the path below the walked folder with `/` separators.

## Context

| Member | Type | Meaning |
|---|---|---|
| `rc.marked()` | `() → Entry[]` | Marked items of the focused pane, else the cursor item |
| `rc.cursor()` | `() → Entry \| null` | The item under the cursor |
| `rc.source` | `{ machine, dir }` | The focused pane |
| `rc.target` | `{ machine, dir } \| null` | The other pane; null without one |
| `rc.args` | object \| string[] | By name for scripts with `@arg` lines, else the positional list |
| `rc.argv` | string[] | The arguments as text, in declaration order |
| `rc.dryRun` | boolean | True in a dry run |
| `rc.changed` | string[] | Started by a folder watch: the changed paths (at most 1 000), else empty |
| `rc.changesLost` | boolean | Started by a folder watch: events were lost or more than 1 000 paths changed |
| `rc.watch` | string \| null | Name of the folder watch that started the script |
| `rc.self` | string | The name of the machine running the script |
| `rc.machines()` | `() → { id, name, os, online }[]` | The online roster |

## Reading

| Call | Signature | Notes |
|---|---|---|
| `rc.stat` | *async* `(path) → Entry` | |
| `rc.exists` | *async* `(path) → boolean` | |
| `rc.list` | *async* `(dir, { mask }) → Entry[]` | `mask` like `*.jpg;*.png` |
| `rc.walk` | *async* `(dir, { mask, files = true, dirs = false, maxDepth, includeHidden = true }) → Entry[]` | Breadth-first; `maxDepth` ≤ 64; fails past `Scripts:MaxWalkEntries` (200 000) |
| `rc.meta` | *async* `(path) → object \| null` | Media details: EXIF taken time, dimensions, tags, duration |
| `rc.checksumVerify` | *async* `(files, { concurrency }) → result` | Verifies `.sha256`, `.md5`, `.sfv` and friends; runs in a dry run too |
| `rc.findDuplicates` | *async* `(paths, { minSize, includeHidden, useIndex }) → result` | Same-content groups; runs in a dry run too |

`checksumVerify` answers `{ ok, total, passed, failed, missing, unreadable, malformed, files: [{ path, status, checksumFile, message }], checksumFiles: [{ path, status, message }] }`.
An unreadable checksum file is reported, not thrown.

`findDuplicates` answers `{ groups: [{ hash, size, wastedBytes, files: [{ path, size, mtime }] }], wastedBytes, truncated }`.

## Changing files

Each call is a job on the machine of its files and a step in the script's undo.

| Call | Signature | Notes |
|---|---|---|
| `rc.mkdir` | *async* `(path, { parents }) → Entry` | |
| `rc.touch` | *async* `(path, { ifExists }) → Entry` | Creates an empty file |
| `rc.rename` | *async* `(entry, newName) → Entry` | In place |
| `rc.copy` | *async* `(src \| src[], destDir, options) → Entry \| Entry[]` | Also between machines; options below |
| `rc.move` | *async* `(src \| src[], destDir, options) → Entry \| Entry[]` | Same options as `copy` |
| `rc.trash` | *async* `(entry \| entry[])` | To the recycle bin / trash |
| `rc.delete` | *async* `(entry \| entry[], { permanent: true, recursive })` | Refuses without `permanent: true` |
| `rc.compress` | *async* `(srcs, archive, { format, level, conflict, queue, queuePosition }) → Entry` | zip, tar, tar.gz, tar.zst |
| `rc.extract` | *async* `(archive, destDir, { mode, conflict, queue, queuePosition }) → Entry` | mode `smart` \| `here` \| `folder` |
| `rc.convert` | *async* `(srcs, target, { preset, crf, quality, maxEdge, bitrate, destDir, naming, conflict, trashOriginals, queue, queuePosition }) → result[]` | Video, audio, images; runs on the machine of the files |
| `rc.checksumCreate` | *async* `(src \| src[], output, { algorithm, format, conflict }) → Entry` | sha256 default; md5, sha1, sha384, sha512, crc32, xxh128; gnu \| bsd \| sfv |
| `rc.run` | *async* `(machine, argv[] \| command, { shell, cwd, env, timeoutMs, stdin }) → result` | A command string needs `shell: true` |

`rc.run` answers `{ exitCode, stdout, stderr, truncated, durationMs, code }`. It runs a program directly (no shell)
unless you pass a command string with `{ shell: true }`; quote with `rc.sh` / `rc.pwsh`.

### Copy and move options

| Option | Values |
|---|---|
| `conflict` | `fail` (default) \| `skip` \| `overwrite` \| `rename` \| `newer` \| `ask` |
| `verify`, `force` | booleans; between machines |
| `queue` | `auto` \| `none` (start now) \| a queue id |
| `queuePosition` | `back` \| `front` |
| `excludeDirs`, `excludeFiles`, `includeFiles` | glob lists (`*`, `?`, `**`) |
| `minSize`, `maxSize` | bytes |
| `minAge`, `maxAge` | days, or a date `YYYY-MM-DD` |
| `excludeOlder`, `excludeHidden`, `excludeSystem` | booleans |
| `retries` (0-100), `retryWaitMs` | retry a file in use or a dropped network share; this machine only |

## Talking to you

| Call | Signature | Notes |
|---|---|---|
| `rc.log` / `rc.warn` / `rc.error` | `(...values)` | To the job console |
| `rc.confirm` | *async* `(message) → boolean` | The job waits until someone answers |
| `rc.prompt` | *async* `(message, default) → string \| null` | The job waits until someone answers |
| `rc.fail` | `(message)` | Stops the script as failed |
| `rc.sleep` | *async* `(ms)` | |
| `rc.command` | *async* `(id, args) → { ok: true }` | Runs an rCommander command in your browser (see below) |

## Progress

Free of charge: these never count against `Scripts:MaxVerbCalls`.

| Call | Signature | Notes |
|---|---|---|
| `rc.steps` | `(names[])` | Declares the steps; the task panel shows *Step n/N* and a checklist |
| `rc.step` | `(name \| n)` | Moves to a step (1-based); the one before is done, skipped ones are skipped |
| `rc.progress` | `(value, total)` \| `('+n')` \| `({ inc })` \| `()` | The bar inside the current step; `()` clears |
| `rc.status` | `(text \| null)` | One line under the steps |

## Helpers

| Call | Signature | Notes |
|---|---|---|
| `rc.parallel` | *async* `(items, n, async fn) → results[]` | `fn` over `items`, `n` at a time, results in order |
| `` rc.sh`…` `` | tagged template → string | Quotes interpolations for POSIX sh |
| `` rc.pwsh`…` `` | tagged template → string | Quotes interpolations for PowerShell |
| `rc.path.join` | `(dir, ...names) → string` | Keeps the machine prefix and the separator style |
| `rc.path.dirname` / `basename` / `ext` | `(path) → string` | |
| `rc.path.withExt` | `(path, ext) → Entry` | |
| `rc.path.withName` | `(path, name) → Entry` | |
| `rc.path.parse` | `(path) → Entry` | Resolves a machine-qualified path |

## `rc.command`

Runs a registered rCommander command (`view.mode.tree`, `app.tasks`, …) in the browser attached in control to the
script's session, and waits up to 30 s for it. Throws when no such browser is attached, the command does not exist, or
it is not allowed from a script: commands that run scripts, start sessions, manage devices, sign in or out, delete
settings, or install updates are refused. In a dry run it only logs.

## Errors

Failed calls throw `RcError` with `code` (`NotFound`, `AlreadyExists`, `AccessDenied`, `Conflict`, `Unsupported`,
`Timeout`, …), `message` and `path`. Catch it like any error:

```js
try {
  await rc.mkdir(rc.path.join(rc.target.dir, 'inbox'))
} catch (e) {
  if (e.code !== 'AlreadyExists') throw e
}
```

## Limits

| Setting | Default | What it stops |
|---|---|---|
| `Scripts:MaxBusySeconds` | 60 | Busy CPU time (waiting for jobs does not count) |
| `Scripts:MaxMemoryMb` | 128 | Memory allocated between two `await`s |
| `Scripts:MaxRecursion` | 256 | Call depth |
| `Scripts:MaxVerbCalls` | 100 000 | `rc.*` calls per run |
| `Scripts:MaxInFlight` | 8 | `rc.*` calls running at once |
| `Scripts:MaxSourceBytes` | 256 KiB | Script size |
| `Scripts:MaxWalkEntries` | 200 000 | Entries one `rc.walk` may return |

Related: [Script headers](Script-headers) · [How a script runs](How-a-script-runs) · [Cookbook](Cookbook)
