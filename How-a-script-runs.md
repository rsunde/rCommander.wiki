> **Under the hood** · where your code actually runs, and why it is allowed to rename files on a machine you are not
> sitting at.

<!-- TODO(menu cut): the second menu cut is in progress (no command in two menus besides the core basics). Check every menu path on this page against the menus once it lands. -->

## The short version

Your browser sends the script's text to **your own tray agent**. The tray agent runs it in a JavaScript engine
([Jint](https://github.com/sebastienros/jint)) on a thread of its own, as a **job** of kind *script*. Every `rc.*`
call that touches files becomes a **child job** on the tray agent of the machine that holds those files. The script waits
for its children, reads their answers, and carries on. When it ends, everything it did is one **undo step**.

```
browser ──► your tray agent ── runs the script (Jint) ──┬─► child job on this machine   (rc.mkdir D:\inbox)
                                                   ├─► child job on home-server     (rc.move home-server:/srv/a …)
                                                   └─► child job on laptop          (rc.copy … laptop:C:\Backup)
```

## What the script can and cannot reach

The script sees **only `rc`**. There is no `require`, no `fetch`, no file system object, no timers beyond
`rc.sleep`. Everything goes through the tray agent as JSON, which means:

- a script cannot read a file the tray agent would not let you read;
- every change shows up in the task panel, lands in a disk queue, can be paused and survives a tray agent restart, exactly
  like a copy you started by hand;
- a guest can never run one. Scripts are for the owner.

`rc.run` is the one door to the outside: it starts a program on a machine. The owner may always use it. Anyone else
needs the machine setting `Verbs:Run:Enabled` **and** the `run` permission. It is off by default, because "run any
program" is the kind of feature that deserves a second thought.

## Dry run

A dry run sets `rc.dryRun` and turns every call that would change something into a plan: the child job validates the
request and reports what it would do, nothing more. Reading calls run for real (`list`, `stat`, `walk`, `meta`), and so
do the two read-only workhorses `rc.checksumVerify` and `rc.findDuplicates`, so a dry run of "dedupe this folder" shows
the actual duplicates. `rc.command` only logs.

## Prompts

`rc.confirm` and `rc.prompt` park the job in *Awaiting decision* and show the question in the task panel. Nobody
there? It waits. Scripts started unattended (by a folder watch) answer themselves: confirm is *yes*, prompt takes its
default, and the console says so.

## The limits, and what each one is for

| Limit | Default | Protects you from |
|---|---|---|
| `MaxBusySeconds` | 60 | `while (true)`. Time spent waiting for jobs does not count, so a script can supervise a six-hour copy |
| `MaxMemoryMb` | 128 | building a 4 GB string by accident; measured between two `await`s |
| `MaxRecursion` | 256 | the function that calls itself forever |
| `MaxVerbCalls` | 100 000 | a loop that renames the same file into oblivion; steps and progress are free |
| `MaxInFlight` | 8 | 10 000 parallel copies; use `rc.parallel(items, n, fn)` |
| `MaxSourceBytes` | 256 KiB | pasting a novel into the editor |
| `MaxWalkEntries` | 200 000 | `rc.walk('C:\\')` |

All of them are machine settings under `Scripts:`. Hitting one ends the script as failed with a message naming it.

## Where scripts live

Saved scripts are part of your profile on the tray agent, so every browser you sign in from has them, and they become
commands (`script.<name>`), palette entries, keys (`@key`) and toolbar buttons (`@toolbar`). Eight more ship with
rCommander as **built-ins**: read-only, listed in their own group, and you can *Copy to my scripts* to change one.
A saved script with the same name overrides the built-in; delete your copy and the original comes back.

## Folder watches

A folder watch (**Tools ▸ Folder watches…**) runs a script when files change in a folder, with no browser open at
all. The script gets `rc.changed` (the changed paths), `rc.changesLost` and `rc.watch` (the watch's name). Changes the
script itself makes do not trigger it again, so a watch that tidies its own folder does not chase its own tail.

Related: [rc reference](rc-reference) · [Your first script](Your-first-script) · [Glossary](Glossary)
