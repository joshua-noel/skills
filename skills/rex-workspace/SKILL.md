---
name: rex-workspace
description: Write a Rex workspace script that opens a project's tabs and panes in one command (coding agent, dev server, logs, git, and so on). Use when the user asks for a Rex workspace, layout, or "open my project setup" script.
---

# Rex workspace scripts

A workspace script is a Lua file. `rex do` runs it against a Rex server, and it opens a fixed set of tabs and panes for one project. If a skill with the current `rex` CLI guide is installed, read it too.

## Before you write

Ask the user, one question at a time, only for what the repo cannot tell you:

1. The project folder (an absolute path).
2. The tabs and what runs in each. Find the commands yourself in the repo's manifest (`package.json` scripts, `Makefile`, `justfile`, and so on) and offer them.
3. Where the script lives. Default: `%AppData%\rex\workspaces\<project>.lua`. Never put it in a repo unless the user asks.

## Script shape

```lua
-- <project>.lua  -- run with: rex new <project>; rex do -s <project> <path>\<project>.lua
local shell = "com.superlogical.terminal.shell"
local dir = rex.args.dir or [[<project folder>]]

local function term(command)
  local options = { cwd = dir }
  if command then options.command = command end
  return rex.layout.block{ flavor = shell, options = options }
end

local function tab(label, layout)
  local w, err = rex.session.new_window{ layout = layout }
  if err ~= nil then error(err, 0) end
  rex.session.set_window_label{ window_id = w.window_id, label = label }
end

tab("agent", term({ "<agent command>" }))
tab("dev", rex.layout.horizontal(0.6, term({ "npm", "run", "dev" }), term(nil)))
tab("git", term(nil))
```

Rules:

- A pane without `command` is a plain shell in `dir`.
- `rex.layout.horizontal(ratio, a, b)` puts panes side by side, and `rex.layout.vertical` stacks them. `ratio` is the share `a` gets.
- Start the coding agent by its own command directly, never through a wrapper, so that Rex can resume it after a restart.
- Check result field names before you use them. `rex api describe session.new_window` and `rex api describe session.set_window_label` print the real arguments and result. Do not guess them.
- `command` is a list: the program, then each argument. No shell reads it. Use `{ "powershell.exe", "-NoLogo", "-Command", line }` only when the line needs a shell, and check that the shell you name is installed (for example PowerShell 7, `pwsh`, may not be).
- A failed call returns `nil, err`. Check `err` on calls that matter.

## Run and check

1. `rex new <project> -c <dir>` creates the session. Skip this if it exists (`rex ls`). It starts with one plain shell tab; the script adds the others.
2. `rex do -s <project> <path>\<project>.lua`.
3. Verify with `rex window ls -s <project>`: each tab must have its label. Read a pane with `rex capture` if a program may have failed. A missing program fails the whole `new_window` call with `executable file not found`.
4. Tell the user the one command that opens the workspace again.

To give the script a palette entry or a key, wrap it as a custom action in `%AppData%\rex\init.lua` (`rex.action`, see https://www.superlogical.com/rex/docs/customize/actions.md). Run `rex config check` after any `init.lua` change.

## Checked

The template above was run on Windows: `rex.args.dir`, `w.window_id`, `set_window_label` and `rex do -s` all worked.
