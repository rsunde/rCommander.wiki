> **Reference** · the words rCommander uses, in one place.

<!-- TODO(menu cut): the second menu cut is in progress (no command in two menus besides the core basics). Check every menu path on this page against the menus once it lands. -->

| Word | Meaning |
|---|---|
| **Tray agent** | The small headless service on each computer that does all the work: browses, indexes, copies, runs jobs, serves the web UI. One per machine. |
| **Web UI** | What you see in the browser. The tray agent serves it at `http://localhost:8223`. Close it and the work carries on. |
| **Tray** | The icon by the clock on Windows. Starts and watches the tray agent, shows jobs that need you. |
| **Machine** | A computer with a tray agent. Also called a *peer* when it is not the one you are on. |
| **Fleet** | All your machines with a tray agent and the same shared key. Organised, unlike a swarm. |
| **Flagship** | The one machine you may mark as leading, for when machines must agree on something. Optional; the others carry on without it. |
| **Machine colour** | The colour and mark each machine wears, the same on every machine you use. |
| **Dock** | The edges around your panes where panels (inspector, tasks, console...) can sit, as tabs, stacks, floating windows or pane tabs. |
| **Panel placement** | Where a panel sits. Drag it by its header or tab, or use View > Panels. |
| **Storage budget** | An optional size limit for rCommander's own data. Over it, the least useful parts are cleared automatically; your own data never is. |
| **Unreachable** | A machine that announces itself but does not answer. Shown with the reason, not as "online". |
| **LAN mode** | The setting that lets a tray agent be reached by your other machines. Off by default. |
| **Shared key** | The one secret every machine of yours knows. Without it, machines do not talk. |
| **Relay** | Your browser only talks to its own tray agent; that tray agent forwards requests to the others. |
| **Pane** | One file view. Arrange as many as you like, in splits and tabs. |
| **Favourite** | A folder you jump to from the star in the pane header (Ctrl+D in Total Commander keys). Groups and separators allowed. Formerly *bookmark*. |
| **Folder look** | The way one folder (or a pattern of folders) is always shown: list mode, thumbnail size, sort, filter, columns. Your own settings come back when you leave. |
| **Fleet search** | One search over the index of every machine at once. |
| **Held request** | A rename, delete or copy for a machine that is off, kept waiting in the task panel and done, after a check, when it is back. |
| **Personality** | A whole way of working (keys, layout, look) borrowed from another file manager: Total Commander, Midnight Commander, yazi, VS Code and friends. |
| **Job** | Anything that takes a while: a copy, a conversion, a script. Lives in the tray agent, shows in the task panel, survives a restart. |
| **Queue** | The line jobs wait in, one per physical disk, so two copies never fight over the same drive. |
| **Entry** | One file a job handles, with its outcome. A copy of 5 000 files has 5 000 entries. |
| **Undo step** | Everything one action did, reversible in one Ctrl+Z, even across machines. |
| **Device** | A phone, tablet or e-reader plugged into one of your machines. Shows as a drive of that machine, one per storage. Never indexed; no undo, no recycle bin. |
| **Index** | The tray agent's list of every file on its drives, so search answers while you type. |
| **Walk** | Reading a whole drive to build or re-check the index. |
| **Change feed** | How the tray agent hears about changes without walking: the NTFS journal, or a file watcher. |
| **Dry run** | Doing everything except the doing: plans and logs only. |
| **Guest** | Someone with the guest password: sees only the folders you share, read-only. |
| **Share** | A folder a guest may see. |
| **Built-in script** | One of the eight scripts that ship with rCommander. Read-only; copy it to change it. |
| **Folder watch** | A rule that runs a script when files change in a folder, with no browser open. |
| **The Long Walk** | The 24 free wallpapers, and the hike that never happened. [Read it](The-Long-Walk). |
