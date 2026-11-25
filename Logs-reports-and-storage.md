> **Recipe** · when something goes wrong, or when rCommander is using more disk than you expected. Results: a report you can post, a log you can read, a data folder you understand.

<!-- TODO(menu cut): the second menu cut is in progress (no command in two menus besides the core basics). Check every menu path on this page against the menus once it lands. -->

A file manager that keeps logs is a file manager that can explain itself. This one does, politely and in a folder you can open.

## Report a problem

1. **Help ▸ Report a problem…** (on a failed task: **Report this…**). If rCommander stopped unexpectedly last time, it says so once, for 30 seconds, and offers the same dialog; **Help ▸ Report a problem…** still reports it later.
2. Choose how much of the past to include (the last 30 minutes, 2 hours or 24 hours, or the window around the failed task).
3. **Read every file in the preview.** The bundle holds a summary, the setup, the task's console and failure, the tray agent log, recent browser activity and the settings.
4. Save the zip, then post it in the prefilled GitHub issue. **Nothing is sent by rCommander.** You decide what leaves, and whether it does.

Masking replaces paths, machine names, addresses and e-mail addresses with neutral tokens. It is **best effort**: a word in free text can slip through, which is why the preview exists. Passwords and keys are always removed, masked or not. If something personal is still in there, switch masking on, rebuild, and read again.

## Logs

rCommander writes a log of what it does into its data folder, one file per day, and removes old ones by itself (**Settings ▸ Machine ▸ Logs** sets the size and age limits once **Show advanced settings** is on). **Help ▸ Open logs folder** or the same entry in the tray menu opens it; the tray one works even when the tray agent is stopped.

A failed task keeps its console and error across a tray agent restart: 90 days for failed tasks, 30 for finished ones. Export its log from the task for the full story, including a timeline.

## Storage

**Settings ▸ Storage** (also **Tools ▸ Storage…**) lists everything rCommander uses on disk, what each part is for and what clearing it does, before you click. The rows
say what they hold: *Search index*, *Files unpacked from archives*, *Copies between machines*, *Task output*,
*Tray agent log*, *Sessions and signed-in browsers* and so on.

- **Caches** can be cleared safely; they are rebuilt when needed.
- **History** (logs, finished tasks, undo, snapshots) can be trimmed by age.
- **Your own data** (*Your settings, favourites, scripts, themes*, which holds folder looks and layouts too, and *This machine's settings and keys*) is never touched.
- **Opened copies**: Clean removes only the copies you have not edited; a copy with edits, or one an app still has open, stays. A few small files are shown but never cleaned.

An optional **storage budget** keeps the total under a size you choose by clearing the least useful parts, oldest first, and lists what it did under Recent cleans. Today's log, young tasks and pinned snapshots are left alone. If only your own data is over the budget, you get a notice, not a deletion.

**Move…** shows the commands for putting the data folder on another disk. It only shows them; you run them. They stop the tray agent, copy, check and restart it, so test them on something unimportant first. rCommander has not yet run these on a real machine of ours, and installs that live in a system folder get no commands, just a note on how to do it by hand.

## Open a file in its own app

**Shift+Enter** or right-click ▸ **Open with default app** opens the file in the app your computer uses for that type,
when you are sitting at that computer, and brings that app to the front. Risky types (programs, scripts) ask first; a
type with no app says so.

A file on another machine opens in place through that machine's network shares first (also ones its rCommander does
not list, and drives you mapped to them), but only when the file there is the same. Otherwise it opens as a **copy**,
and the message says which way it went and why. Opening the same unchanged file again reuses that copy instead of
downloading it again.

**Tools ▸ Opened copies…** lists the copies with the space they take, copies your changes back, and has **Remove all
unchanged**. Unchanged copies are removed after a day, changed ones after a month.

If the other machine's file server runs somewhere rCommander cannot look (Samba in Docker, for example), list its
shares under **Settings ▸ Machine ▸ Sharing** on that machine.

**Open with…** is gone for now: Windows does not show its app chooser for the background tray agent.

## What the status words mean

| Word | Meaning |
|---|---|
| **online** | The machine answered recently. |
| **unreachable** | It announces itself but does not answer; the reason is shown (refuses, no answer, rejects the key). |
| **offline** | Not heard from; shows when it was last seen. |
| **unknown** | This computer's own tray agent stopped answering, so nothing can be said about the others. |
| **live** | Changes in this folder really arrive. |
| **read hh:mm** | Read at that time, not watched; the reason is shown. |

The index badge sits next to a pane's machine button: a quiet dot while all is well, a warning when not. Hover it for
the details, click it for the per-drive popover. A folder the index cannot read is named there with why: damaged on
disk (with the Windows disk check that repairs it and a Copy button) or access denied. **Skip this folder** leaves it
out of the index and search; a drive with several such folders has **Skip all**. The details count the folders left
out, with an **Edit** link to that list in **Settings ▸ Index**.

Related: [How it fits together](How-it-fits-together) · [Glossary](Glossary) · [Five minutes with rCommander](Five-minutes-with-rCommander)
