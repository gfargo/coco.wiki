# Coco UI

`coco ui` is Coco's full-screen Git workstation. It builds on the interactive log work and moves toward a terminal-native alternative to GitKraken, lazygit, and gitui for daily repository work.

`coco log -i` remains supported. Internally it opens `coco ui --view history`, so existing muscle memory keeps working while new workflows grow around the broader `coco ui` entrypoint.

## Start The Workstation

```bash
# Open the history browser
coco ui

# Start on worktree status
coco ui --view status

# Start on the focused diff surface
coco ui --view diff

# Keep using the existing interactive log entrypoint
coco log -i

# Browse all refs or filter history before opening
coco ui --all
coco ui --branch feature/ui --path src --limit 500

# Force a theme preset
coco ui --theme catppuccin
NO_COLOR=1 coco ui
```

If `coco ui` is not running in a TTY, Coco falls back to non-interactive output so automation and packaged CLI smoke checks do not hang.

## Layout

The UI uses a persistent Git workstation layout:

- **Header**: command, repository, branch, dirty state, provider/PR state, and search text.
- **Sidebar**: status, branches, tags, stashes, and worktrees.
- **Main panel**: history graph, worktree file list, or dedicated diff view.
- **Right dock**: contextual inspector in history mode, commit compose box in status/diff modes.
- **Footer**: 3-5 context-sensitive key hints.

The goal is calm density. Common actions stay visible; advanced or destructive actions move behind help, command palette, or confirmation prompts.

## Views

| View | Command | Purpose |
|------|---------|---------|
| History | `coco ui --view history` | Browse commits, refs, changed files, and commit metadata. |
| Status | `coco ui --view status` | Select changed files, stage/unstage, revert with confirmation, and compose commits. |
| Diff | `coco ui --view diff` | Inspect the selected worktree file diff with hunk navigation and hunk staging. |

History mode starts in compact graph mode. Press `g` for full graph mode when you want higher topology fidelity, graph continuation rows, wider branch lanes, and distinct ref labels.

## Worktree And Diff Workflow

In status view:

- `j` / `k` or arrows move through changed files.
- `Enter` opens the selected file in the dedicated diff view.
- `Space` stages or unstages the selected file.
- `z` asks to revert the selected file. Press `y` to confirm or `n`/`Esc` to cancel.

In diff view:

- `j` / `k` move between hunks.
- `PageUp` / `PageDown` scroll the diff.
- `Space` stages or unstages the selected hunk.
- `z` asks to revert the selected hunk. Press `y` to confirm or `n`/`Esc` to cancel.
- `Esc` returns to the file list.

Real diffs stay in the main panel so long diffs do not overflow the right dock. The right dock stays focused on metadata and commit actions.

## Commit Compose

Status and diff views show a commit box in the right dock.

| Key | Action |
|-----|--------|
| `e` | Edit the commit summary/body fields. |
| `Tab` | Switch fields while editing. |
| `Enter` | Move from summary to body, or finish body editing. |
| `Ctrl+U` | Clear the active field while editing. |
| `Esc` | Leave edit mode. |
| `c` | Commit staged changes with the current draft. |
| `I` | Ask for an AI commit draft after explicit confirmation. |

Manual commits require staged changes and a non-empty summary. Hook failures are shown in the TUI status/commit feedback instead of breaking terminal state.

AI drafts are opt-in. Pressing `I` shows a confirmation panel with an estimated token impact before Coco calls a provider. Confirmed AI drafts populate editable summary/body fields; they do not commit automatically.

## Keybindings

| Key | Action |
|-----|--------|
| `q`, `Ctrl+C` | Quit |
| `?` | Help |
| `:` | Command palette |
| `/` | Search/filter history |
| `Esc` | Cancel, close modal, or return from diff to status |
| `j` / `k`, arrows | Move selection |
| `PageUp` / `PageDown` | Scroll history/detail/diff where relevant |
| `gg` / `G` | Jump to first or last visible commit |
| `n` / `N` | Next or previous visible search result |
| `Tab` / `Shift+Tab` | Move focus, or switch commit fields while editing |
| `[` / `]` | Previous or next sidebar tab |
| `1`-`5` | Jump to sidebar tabs |
| `g` | Toggle compact/full history graph |
| `r` | Refresh repository context |
| `Enter` | Open selected file diff from status view |
| `Space` | Stage/unstage selected file or hunk |
| `z` | Revert selected file or hunk after confirmation |
| `e` | Edit commit compose fields |
| `c` | Commit staged changes |
| `I` | Confirm and generate an AI commit draft |

## GitKraken Migration Notes

| GitKraken concept | Coco UI equivalent today | Roadmap |
|-------------------|--------------------------|---------|
| Commit graph | History view with compact/full graph modes | Richer branch lane coloring and merge readability |
| File tree / changes panel | Status view | Collapsible path tree and multi-select workflows |
| Diff view | Dedicated diff view | Side-by-side diff and richer hunk affordances |
| Stage file/hunk | `Space` in status/diff | Batch staging and mouse support later |
| Commit panel | Right-dock commit compose | Commit templates and amend/reword polish |
| AI commit summary | Confirmed `I` draft action | Cost/model selector and dynamic model strategy |
| PR/provider panel | Header and sidebar/provider context | Deeper PR review and branch targeting |

## Manual QA Checklist

Use this checklist when validating changes to the TUI:

- Clean repo: `coco ui`
- Dirty repo with staged, unstaged, and untracked files: `coco ui --view status`
- Long diff file: open status, press `Enter`, scroll with `PageDown`
- Hunk flow: press `j`/`k`, `Space`, then refresh/status check
- Revert safety: press `z`, cancel with `n` and `Esc`, then confirm only on disposable changes
- Commit compose: edit summary/body with `e`, commit staged changes with `c`
- AI draft: press `I`, cancel once, then confirm in a test repo/provider setup
- Narrow terminal: verify minimum-size messaging
- Wide terminal: verify panels remain stable
- `NO_COLOR=1 coco ui`
- Non-TTY fallback: `coco ui < /dev/null`

## Troubleshooting

- **The UI does not open**: verify the command is running in a real TTY.
- **Colors look wrong**: try `NO_COLOR=1 coco ui` or set `logTui.theme.preset` to `monochrome`.
- **A commit is blocked by hooks**: the commit box shows hook output. Fix or restage the affected files, then commit again.
- **AI draft is not running**: AI calls require explicit `I` confirmation and a configured provider.

Plain `coco log --format table` and `coco log --format json` remain the stable interfaces for scripts.
