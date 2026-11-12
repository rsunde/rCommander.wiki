> **Reference** · the comment lines at the top of a script that turn it into a command.

A script's first lines can be `// @key value` comments. rCommander reads them until the first line that is neither
blank nor a comment.

```js
// @name tidy-downloads
// @desc Sort Downloads into folders by type.
// @key ctrl+alt+t
// @toolbar Daily
// @arg olderThan number = 7 "Only files older than (days)"
// @arg dryFirst bool = true "Show the plan first"
```

## The headers

| Header | Value | Effect |
|---|---|---|
| `@name` | a short name, e.g. `tidy-downloads` | The script's name; it becomes the command `script.<name>` |
| `@desc` | one line | Shown in the palette, the picker and the toolbar tooltip |
| `@key` | a key sequence, e.g. `ctrl+alt+t` | Binds the script in the file list; a clash with an existing key is reported, not bound |
| `@confirm` | none, or `false` | Asks before running (skipped for scripts with `@arg`: the form is the confirmation) |
| `@toolbar` | a toolbar name | Adds a button for the script to that toolbar; an unknown name creates it |
| `@arg` | see below | One input field on the arguments form; repeat for more |

## `@arg`

```
// @arg <name>[?] <type> [= default] ["label"]
```

| Part | Meaning |
|---|---|
| `name` | Letters, digits, `_`; starts with a letter or `_`; up to 64 characters |
| `?` | Optional: may be left empty (the value is then `null`) |
| `type` | `string`, `number`, `bool`, `path`, `choice(a\|b\|c)` |
| `= default` | The prefilled value; quote it if it has spaces: `= "no extension"` |
| `"label"` | What the form shows; defaults to the name |

### Required or not

| Type | Without a default |
|---|---|
| `string`, `number`, `choice` | required |
| `bool` | `false` |
| `path` | the target pane's folder, else the source pane's |

A default must be valid for its type: `choice(a|b) = c` is an error. A line that does not parse is reported when you
save or run the script, with the reason.

### What the script sees

`rc.args` is an object by name: `rc.args.olderThan` is a number, `rc.args.dryFirst` a boolean, a `path` argument a
machine-qualified path. `rc.argv` has the same values as text, in declaration order.

### The form

Running a script with `@arg` lines opens a form prefilled with the values you used last time (else the defaults).
**Enter** runs, **Alt+Enter** does a dry run, **Esc** cancels. Wrong values come back from the tray agent per field.
A toolbar button can carry preset values and then runs without the form: **Shift+click** opens it anyway,
**Alt+click** is a dry run.

Related: [rc reference](rc-reference) · [Your first script](Your-first-script)
