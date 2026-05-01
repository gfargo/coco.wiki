# Interactive Log TUI

`coco log -i` remains supported and now opens the broader [`coco ui`](https://github.com/gfargo/coco/wiki/Coco-UI) workstation in history mode.

Use this page when you specifically care about the history/log experience. For status, dedicated diff viewing, staging, hunk actions, commit compose, AI drafts, and GitKraken migration notes, see the full [`Coco UI`](https://github.com/gfargo/coco/wiki/Coco-UI) guide.

## Start The TUI

```bash
# Open the interactive log
coco log -i

# Equivalent primary entrypoint
coco ui --view history

# Override the default interactive history window
coco ui --view history --limit 500

# Browse all local and remote refs
coco ui --view history --all

# Filter the loaded history before opening
coco ui --view history --path src
```

If the command is not running in a TTY, Coco falls back safely so automation and smoke tests do not hang.

By default, stdout/JSON `coco log` loads 30 commits, while `coco log -i` starts with 300 commits so the TUI has a useful browsing window. When you scroll near the end of the loaded commit buffer, the TUI loads the next older 300-commit batch automatically. Use `--limit` to cap the loaded history explicitly.

## Layout

The history view uses the same persistent multi-panel layout as `coco ui`:

- **Header**: repository, branch, dirty state, PR/provider summary, active search text, and a `›`-separated breadcrumb showing where you are in the navigation stack (e.g. `history › diff`).
- **Sidebar**: tabs for status, branches, tags, stashes, and worktrees.
- **Commits**: searchable commit graph/list with compact and full graph modes.
- **Right dock**: selected commit metadata, changed files, file stats, and selected-file hunk preview.
- **Footer**: two slots — view-specific contextual hints on the left, and persistent global affordances anchored to the right (`g jump · < back · ? help · : cmds · q quit`).

The UI intentionally avoids showing every workflow at once. Advanced actions live behind the command palette, help panel, or confirmation prompts.

## Navigation

Even though `coco log -i` opens the history view, the full `coco ui` navigation model is available — you can jump to status, diff, compose, branches, tags, or stash without re-running the command. Press `g` to start a chord:

- `g h` — history (clears the navigation stack)
- `g s` — status
- `g d` — diff
- `g c` — compose
- `g b` — branches
- `g t` — tags
- `g z` — stash
- `g g` — jump to first commit

`<` or `Esc` pops the navigation stack to return to where you came from. See [`Coco UI`](https://github.com/gfargo/coco/wiki/Coco-UI) for the complete view catalog and per-view actions.

> **Note:** As of v0.34.0, `g` is a chord prefix — pressing it alone no longer toggles the graph. The graph toggle moved to `\`.

## Keybindings

| Key | Action |
|-----|--------|
| `q`, `Ctrl+C` | Quit |
| `?` | Toggle help overlay (grouped Global / This view) |
| `/` | Search/filter commits (and other views once you've navigated to them) |
| `<`, `Esc` | Pop the navigation stack. Esc also closes search, help, palette, and confirmation modes. |
| `j` / `k`, arrow keys | Move in the focused panel |
| `PageUp` / `PageDown` | Page commits, or page the detail diff preview when detail is focused |
| `g` | Chord prefix — see Navigation above |
| `gg` | Jump to first visible commit |
| `G` | Jump to last visible commit |
| `n` / `N` | Next or previous visible search result |
| `Tab` / `Shift+Tab` | Move focus between panels |
| `[` / `]` | Previous or next sidebar tab |
| `1`-`5` | Jump to sidebar tabs: status, branches, tags, stashes, worktrees |
| `\` | Toggle compact/full graph display *(was `g` before v0.34.0)* |
| `r` | Refresh repository context |
| `:` | Open the interactive command palette — fuzzy filter, recently-used at the top, runs any keybinding or workflow action |

Status and diff view keys are documented in [`Coco UI`](https://github.com/gfargo/coco/wiki/Coco-UI).

## Search

Search uses ranked fuzzy matching across commit hash, date, author, message, and refs. Exact and prefix matches rank higher, while fuzzy matches still make quick filters useful for abbreviated intent.

The commit panel shows the visible match count as `filtered/total commits`.

When more history is available, the commit panel shows `more below`. As you move near the end of the loaded list, it briefly shows `loading older commits` while fetching the next batch.

## Detail Preview

Selecting a commit loads details lazily for that commit only. The detail panel includes:

- full hash, author, date, refs, and message body,
- changed file list,
- commit-level numstat summary,
- per-file additions/deletions or binary marker,
- selected-file hunk preview.

When the detail panel is focused, `j`/`k` move through changed files and `PageUp`/`PageDown` scroll the preview window.

## Theme Configuration

`coco log -i` supports semantic theme presets through `.coco.config.json`:

```json
{
  "logTui": {
    "theme": {
      "preset": "catppuccin",
      "borderStyle": "round"
    }
  }
}
```

Supported presets:

- `default`
- `monochrome`
- `catppuccin`
- `gruvbox`

You can override individual semantic color tokens:

```json
{
  "logTui": {
    "theme": {
      "preset": "gruvbox",
      "colors": {
        "accent": "#83a598",
        "focusBorder": "#8ec07c",
        "selection": "#504945"
      }
    }
  }
}
```

`NO_COLOR=1` is respected and forces a readable monochrome theme. Dumb or legacy terminals use the ASCII-compatible border path.

## Automation-Safe Output

Use the non-interactive modes for scripts:

```bash
coco log --format table
coco log --format json
coco log --commit HEAD --format json
```

`coco log -i` is meant for human inspection. Plain stdout and JSON output should remain stable for automation, release tooling, and tests.
