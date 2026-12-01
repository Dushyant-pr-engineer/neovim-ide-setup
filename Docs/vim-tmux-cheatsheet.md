# Vim & Tmux Cheat Sheet

Tailored to the config in `neovim-ide-setup/` — leader is `<Space>`, tmux prefix is `Ctrl-a`.

> **macOS Option key:** shortcuts written `Alt-…` fire on the **left** Option key
> (Ghostty `macos-option-as-alt = left` / Alacritty `option_as_alt = "OnlyLeft"`).
> The right Option key still types accented characters (`é`, `–`, …), so it won't
> trigger these bindings.

## Tmux

### Sessions

| Shortcut              | Action                            |
| --------------------- | --------------------------------- |
| `tmux new -s NAME`    | New named session                 |
| `tmux attach -t NAME` | Attach to a session               |
| `tmux ls`             | List sessions                     |
| `prefix d`            | Detach from session               |
| `prefix s`            | Switch session (interactive list) |
| `prefix $`            | Rename session                    |

### Windows

| Shortcut                | Action                                                                                                                             |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `prefix c`              | New window                                                                                                                         |
| `prefix ,`              | Rename window                                                                                                                      |
| `prefix n` / `prefix p` | Next / previous window                                                                                                             |
| `prefix 1-9`            | Jump to window number (windows are numbered from 1 — `base-index 1` — so `prefix 0` does nothing unless you have 10+ windows open) |
| `prefix w`              | Window list (interactive)                                                                                                          |
| `prefix &`              | Kill window                                                                                                                        |

### Panes

| Shortcut                | Action                                                                         |
| ----------------------- | ------------------------------------------------------------------------------ |
| `prefix \`              | Split horizontally (custom — keeps current path; no Shift, symmetric with `-`) |
| `prefix -`              | Split vertically (custom — keeps current path)                                 |
| `Ctrl-h/j/k/l`          | Move between panes — **and** into/out of Neovim splits (vim-tmux-navigator)    |
| `prefix z`              | Zoom/unzoom current pane                                                       |
| `prefix x`              | Kill current pane                                                              |
| `prefix {` / `prefix }` | Swap pane left / right                                                         |
| `prefix Ctrl-arrow`     | Resize pane                                                                    |
| `prefix q`              | Show pane numbers                                                              |
| `Alt-1` ... `Alt-5`     | Jump directly to pane N (matches the number shown by `prefix q`)               |

### Copy mode (vi-style, since `mode-keys vi` is set)

| Shortcut   | Action                                        |
| ---------- | --------------------------------------------- |
| `prefix [` | Enter copy mode                               |
| `v`        | Start selection (in copy mode)                |
| `y`        | Yank selection and exit copy mode             |
| `prefix ]` | Paste                                         |
| `q`        | Exit copy mode                                |
| Mouse drag | Select and auto-copy (`mouse on` + tmux-yank) |

### Plugins (installed via `prefix I`)

| Shortcut        | Action                                                                 |
| --------------- | ---------------------------------------------------------------------- |
| `prefix I`      | Install plugins listed in `tmux.conf`                                  |
| `prefix U`      | Update plugins                                                         |
| `prefix Ctrl-s` | Manually save session (tmux-resurrect)                                 |
| `prefix Ctrl-r` | Manually restore session (tmux-resurrect)                              |
| —               | tmux-continuum auto-saves every 15 min and auto-restores on tmux start |

### Claude Code inside tmux

- `Shift+Enter` inserts a newline instead of submitting (needs `allow-passthrough on` + `extended-keys` — already set).
- Desktop notifications reach the outer terminal correctly with the same settings.
- Run Claude Code in its own window (`prefix c`), keep Neovim in another, flip with `prefix 1` / `prefix 2`.

---

## Neovim

Leader key is `<Space>`.

### Modes

| Key                  | Mode                                |
| -------------------- | ----------------------------------- |
| `i` / `a`            | Insert (before / after cursor)      |
| `v` / `V` / `Ctrl-v` | Visual / Visual line / Visual block |
| `Esc` or `Ctrl-c`    | Back to Normal                      |
| `:`                  | Command-line mode                   |
| `R`                  | Replace mode                        |

### Movement

| Key                   | Action                                            |
| --------------------- | ------------------------------------------------- |
| `h j k l`             | Left / down / up / right                          |
| `w` / `b` / `e`       | Next word / back word / end of word               |
| `0` / `^` / `$`       | Start of line / first non-blank / end of line     |
| `gg` / `G`            | Top / bottom of file                              |
| `{n}G` or `:n`        | Go to line n                                      |
| `Ctrl-d` / `Ctrl-u`   | Half-page down / up (custom: recentres with `zz`) |
| `%`                   | Jump to matching bracket                          |
| `*` / `#`             | Search word under cursor forward / backward       |
| `f{char}` / `t{char}` | Jump to / till next char on line                  |
| `` `mark `` / `'mark` | Jump to exact / line position of a mark           |

### Select whole file (`ggVG` and combos)

`gg` jumps to the top, `V` starts linewise visual select, `G` extends it to the bottom — chain on an operator/register to act on the whole file in one go.

| Key               | Action                                                                                                  |
| ----------------- | ------------------------------------------------------------------------------------------------------- |
| `ggVG`            | Select the entire file (linewise visual)                                                                |
| `ggVGy`           | Select whole file and yank (unnamed register)                                                           |
| `ggVGd`           | Select whole file and delete                                                                            |
| `ggVGc`           | Select whole file and change (delete + enter Insert)                                                    |
| `ggVG=`           | Select whole file and re-indent                                                                         |
| `ggVG>` / `ggVG<` | Select whole file and indent / outdent once                                                             |
| `ggVGJ`           | Select whole file and join into one line                                                                |
| `ggVG"+y`         | Select whole file and yank to system clipboard                                                          |
| `Cmd-a`           | Same as `ggVG"+y` (custom remap; needs `keybind = cmd+a=unbind` in Ghostty config so it reaches Neovim) |
| `ggyG`            | Equivalent to `ggVGy` without visual mode (yank from cursor's start-of-file to end-of-file)             |

### Editing

| Key                       | Action                                                     |
| ------------------------- | ---------------------------------------------------------- |
| `x`                       | Delete char                                                |
| `dd` / `yy`               | Delete / yank line                                         |
| `dw` / `de` / `d$`        | Delete to next word / end of word / end of line            |
| `cw`, `ciw`, `ci"`, `ci(` | Change word / inner word / inside quotes / inside parens   |
| `p` / `P`                 | Paste after / before cursor                                |
| `u` / `Ctrl-r`            | Undo / redo                                                |
| `.`                       | Repeat last change                                         |
| `>>` / `<<`               | Indent / outdent line                                      |
| `J` (normal)              | Join line below, cursor stays put (custom remap)           |
| `J` / `K` (visual)        | Move selected lines down / up, reselect (custom remap)     |
| `<leader>p` (visual/x)    | Paste over selection without overwriting register (custom) |
| `<leader>y`               | Yank to system clipboard (custom)                          |
| `<leader>Y`               | Yank line to system clipboard (custom)                     |
| `<leader>f`               | Format buffer via conform.nvim (custom)                    |

### Search & replace

| Key                         | Action                                                                                                                                     |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `/pattern` / `?pattern`     | Search forward / backward                                                                                                                  |
| `n` / `N`                   | Next / previous match                                                                                                                      |
| `:%s/old/new/g`             | Replace all in file                                                                                                                        |
| `:%s/old/new/gc`            | Replace all, confirm each                                                                                                                  |
| —                           | Search is case-insensitive by default; typing any uppercase letter in the pattern makes it case-sensitive again (`ignorecase`+`smartcase`) |
| `/pattern\c` / `/pattern\C` | Force a single search to be case-insensitive / case-sensitive, overriding the above                                                        |

### Folding (treesitter-based)

Folds start fully open (`foldlevel`/`foldlevelstart = 99`) — these are for when you fold something manually and want it back.

| Key         | Action                                                         |
| ----------- | -------------------------------------------------------------- |
| `za`        | Toggle fold under cursor                                       |
| `zo` / `zc` | Open / close fold under cursor                                 |
| `zO` / `zC` | Open / close fold under cursor, recursively (nested folds too) |
| `zR`        | Open all folds in buffer                                       |
| `zM`        | Close all folds in buffer                                      |
| `zj` / `zk` | Jump to next / previous fold                                   |

### Windows, buffers, files

| Key                           | Action                                                                                        |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| `<leader>pv`                  | Open file explorer (`:Ex`, custom)                                                            |
| `<leader>pf`                  | Telescope: find files (custom)                                                                |
| `Ctrl-p`                      | Telescope: git files (custom)                                                                 |
| `<leader>ps`                  | Telescope: grep string across the whole project, prompts for input (custom)                   |
| `<leader>pg`                  | Telescope: grep string scoped to one folder — prompts for a directory, then a search (custom) |
| `:bn` / `:bp`                 | Next / previous buffer                                                                        |
| `:bd` / `<leader>bd`          | Close buffer                                                                                  |
| `Ctrl-w s` / `Ctrl-w v`       | Split window horizontally / vertically                                                        |
| `<leader>b1` ... `<leader>b9` | Jump directly to buffer tab N (bufferline)                                                    |
| `Alt-,` / `Alt-.`             | Previous / next buffer tab (bufferline)                                                       |
| `Ctrl-o` / `Ctrl-i`           | Jump back / forward in jumplist — **the fast way back** after `gd` jumps you to another file  |

`<leader>b1`–`b9` follow the **visible tab numbers** (bufferline `numbers = "ordinal"`). They're separate from Harpoon's `<leader>1`–`4` below — that's a curated 4-file list whose numbers don't track the tab bar.

### File management (Neo-tree + netrw)

Neo-tree is the main explorer. Open it, move the cursor onto a file or folder, then use the single-key actions below.

| Key         | Action                                                              |
| ----------- | ------------------------------------------------------------------- |
| `<leader>e` | Toggle Neo-tree sidebar (custom)                                    |
| `<leader>o` | Show / focus Neo-tree without toggling it closed (custom)           |
| `?`         | Show all Neo-tree keymaps (in the tree)                             |
| `R`         | Refresh the tree — use after changes made outside nvim (in the tree) |
| `q`         | Close the Neo-tree window (in the tree)                             |

#### Create a file or folder

| Key               | Action                                                                                              |
| ----------------- | --------------------------------------------------------------------------------------------------- |
| `a`               | New file — prompts for a name, created in the folder under the cursor (or the cursor file's folder) |
| `a` + `dir/name`  | Type a path with `/` to create missing parent folders and the file in one go                        |
| `a` + `name/`     | A trailing `/` creates a folder instead of a file                                                   |
| `A`               | New directory (always a folder)                                                                     |
| `:e path/to/file` | Command-line alternative — opens a new buffer; the file exists on disk once you `:w`                |

#### Rename a file

| Key                | Action                                                                                |
| ------------------ | ------------------------------------------------------------------------------------- |
| `r`                | Rename the file/folder under the cursor (type the new name, `Enter` to confirm)       |
| `:saveas new-name` | Command-line alternative — saves the current buffer under a new name (old file stays) |

#### Move a file

| Key | Action                                                                                                |
| --- | ----------------------------------------------------------------------------------------------------- |
| `m` | Move — prompts for the new full path (edit the path, `Enter` to confirm)                              |
| `x` | Cut the file to the clipboard, then move to the target folder and press `p` to paste (moves it there) |

#### Copy a file

| Key | Action                                                                   |
| --- | ------------------------------------------------------------------------ |
| `c` | Copy — prompts for the new full path                                     |
| `y` | Copy to clipboard, then move to the target folder and press `p` to paste |

#### Delete a file

| Key                      | Action                                                                                                    |
| ------------------------ | --------------------------------------------------------------------------------------------------------- |
| `d`                      | Delete the file/folder under the cursor — asks for confirmation; **permanent, no trash**                  |
| `:!rm %` / `:!rm -r dir` | Command-line alternative — `%` is the current file; the buffer stays open until you `:bd`                 |

> Neo-tree updates open buffers when you rename or move a file from the tree, so you don't end up editing a path that no longer exists. Changes made with shell commands (`mv`, `rm`) outside nvim need `R` to show up.

#### Netrw fallback (`<leader>pv`)

`<leader>pv` opens the built-in netrw explorer instead of Neo-tree — handy when the sidebar is closed.

| Key     | Action                                                      |
| ------- | ----------------------------------------------------------- |
| `%`     | New file (prompts for a name)                               |
| `d`     | New directory                                               |
| `R`     | Rename / move the file under the cursor (type the new path) |
| `D`     | Delete the file under the cursor (asks for confirmation)    |
| `-`     | Go up one directory                                         |
| `Enter` | Open file / enter directory                                 |

### LSP (on attach — `gopls`, `pyright`, `intelephense`, `ts_ls`, `ruff`, `terraformls`, etc.)

| Key           | Action                             |
| ------------- | ---------------------------------- |
| `gd`          | Go to definition                   |
| `K`           | Hover docs                         |
| `<leader>vws` | Workspace symbol search            |
| `<leader>vd`  | Show diagnostic in floating window |
| `[d` / `]d`   | Previous / next diagnostic         |
| `<leader>vca` | Code action                        |
| `<leader>vrr` | References                         |
| `<leader>vrn` | Rename symbol                      |

### Completion (blink.cmp)

| Key                           | Action               |
| ----------------------------- | -------------------- |
| `Ctrl-space`                  | Open completion menu |
| `Ctrl-y`                      | Accept completion    |
| `Tab` / `Shift-Tab` or arrows | Navigate suggestions |

### Git (fugitive + gitsigns + lazygit + telescope)

| Key             | Action                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------- |
| `<leader>gs`    | Open `:Git` status (fugitive)                                                            |
| `<leader>gg`    | Open LazyGit in a floating window — branch tree, staging, rebase, stash, all interactive |
| `<leader>gf`    | Telescope: changed files (`git status`) — VS Code SCM panel-style file list              |
| `<leader>gb`    | Toggle inline current-line git blame (gitsigns)                                          |
| `]h` / `[h`     | Jump to next / previous changed hunk (gitsigns)                                          |
| `<leader>hp`    | Preview hunk diff in a popup (gitsigns)                                                  |
| `<leader>hs`    | Stage hunk (gitsigns)                                                                    |
| `<leader>hr`    | Reset/discard hunk (gitsigns)                                                            |
| gitsigns gutter | Shows added/changed/removed lines automatically                                          |

Statusline (lualine) shows the current branch name at the bottom at all times — no key needed.

#### LazyGit essentials (inside the `<leader>gg` popup)

Jump between panels with `<tab>` / `h` / `l`, or `1`-`5` (Status, Files, Branches, Commits, Stash).

##### Committing

| Key                  | Panel  | Action                                                                                            |
| -------------------- | ------ | ------------------------------------------------------------------------------------------------- |
| `c`                  | Files  | Commit staged changes (opens editor for message)                                                  |
| `C`                  | Files  | Commit with Claude-generated message (custom binding, see `lazygit/config.yml`)                   |
| `A`                  | Files  | Amend last commit                                                                                 |
| `:cq` then `<enter>` | editor | Bail out of the commit message editor — aborts the commit entirely (or clear the message + `:wq`) |

##### Staging

| Key     | Panel | Action                               |
| ------- | ----- | ------------------------------------ |
| `space` | Files | Stage / unstage selected file        |
| `a`     | Files | Stage / unstage all files            |
| `x`     | Files | Discard changes to selected file     |
| `D`     | Files | Reset options menu (mixed/hard/soft) |

##### Branches / checkout

| Key     | Panel    | Action                                   |
| ------- | -------- | ---------------------------------------- |
| `space` | Branches | Checkout selected branch                 |
| `c`     | Branches | Checkout branch by name (type to search) |
| `-`     | Branches | Checkout previous branch                 |
| `n`     | Branches | New branch                               |
| `F`     | Branches | Force checkout (discard local changes)   |
| `M`     | Branches | Merge selected branch into current       |
| `r`     | Branches | Rebase current branch onto selected      |

##### Stash

| Key     | Panel | Action                                            |
| ------- | ----- | ------------------------------------------------- |
| `s`     | Files | Stash all changes (push)                          |
| `S`     | Files | Stash options menu (e.g. stash staged only)       |
| `space` | Stash | Apply selected stash (keeps it in the stash list) |
| `g`     | Stash | Pop selected stash (applies + removes it)         |
| `d`     | Stash | Drop selected stash                               |

##### Pull / Push

| Key | Action                      |
| --- | --------------------------- |
| `p` | Pull (works from any panel) |
| `P` | Push (works from any panel) |

### Harpoon (quick file switching)

| Key                           | Action                                                                                                                                                               |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `<leader>a`                   | Add current file to Harpoon                                                                                                                                          |
| `Ctrl-e`                      | Toggle Harpoon quick menu                                                                                                                                            |
| `<leader>1` / `2` / `3` / `4` | Jump to Harpoon file 1-4 — a curated list, distinct from bufferline's `<leader>b1`–`b9` tab jump (remapped off `Ctrl-h/j/k/l` to avoid clashing with tmux-navigator) |

### Testing (neotest + neotest-phpunit)

| Key          | Action                                       |
| ------------ | -------------------------------------------- |
| `<leader>tt` | Run nearest test (function under cursor)     |
| `<leader>tf` | Run all tests in current file                |
| `<leader>ts` | Toggle test summary sidebar (pass/fail tree) |
| `<leader>to` | Open output for test under cursor            |
| `<leader>tO` | Toggle persistent test output panel          |

### Debugging (DAP — PHP, JavaScript/TypeScript)

| Key          | Action                         |
| ------------ | ------------------------------ |
| `<leader>dc` | Continue / start debug session |
| `<leader>dn` | Step over (next)               |
| `<leader>di` | Step into                      |
| `<leader>do` | Step out                       |
| `<leader>db` | Toggle breakpoint              |
| `<leader>dB` | Set conditional breakpoint     |
| `<leader>dr` | Open REPL                      |
| `<leader>dl` | Run last debug config          |
| `<leader>du` | Toggle debug UI                |

### Undo history

| Key         | Action          |
| ----------- | --------------- |
| `<leader>u` | Toggle Undotree |

### Which-key

Press `<Space>` (or any prefix) and pause — a popup lists every available leader mapping, so this cheat sheet is really just a backup for the built-in one.

---

## Tmux ↔ Neovim (unified navigation)

`Ctrl-h/j/k/l` moves between panes whether the focused pane is tmux or a Neovim split — no separate keybinding sets to remember, no need to check which one you're in first.
