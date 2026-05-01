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

- **Header**: command, repository, branch, dirty state, provider/PR state, search text, and a `›`-separated breadcrumb showing where you are in the navigation stack (e.g. `history › diff`).
- **Sidebar**: status, branches, tags, stashes, and worktrees tabs.
- **Main panel**: the active view — history graph, status, diff, compose, branches, tags, or stash.
- **Right dock**: contextual inspector that adapts to the active view.
- **Footer**: two slots — view-specific contextual hints on the left, and persistent global affordances anchored to the right (`g jump · < back · ? help · : cmds · q quit`).

The goal is calm density. Common actions stay visible; advanced or destructive actions move behind help, the command palette, or confirmation prompts.

## Views

`coco ui` has seven top-level views. Each is a first-class destination — reachable from any other view through the navigation stack.

| View | Chord | Start flag | Purpose |
|------|-------|------------|---------|
| History | `g h` | `--view history` | Browse commits, refs, changed files, and commit metadata. |
| Status | `g s` | `--view status` | Select changed files, stage/unstage, revert with confirmation. |
| Diff | `g d` | `--view diff` | Inspect the selected commit or worktree file diff with hunk navigation and staging. |
| Compose | `g c` | — | Full-screen commit draft editor with summary/body cursors, AI draft, and hook feedback. |
| Branches | `g b` | — | List local branches with divergence info; checkout/delete/create-PR via workflow keys. |
| Tags | `g t` | — | List tags. |
| Stash | `g z` | — | List stashes; apply/drop via workflow keys. (`gs` is reserved for status, so stash uses `gz`.) |

The `--view` flag accepts `history`, `status`, or `diff` for the historical command-line surface. The other views are reached interactively via chords (`g c` / `g b` / `g t` / `g z`) or by pressing `Enter` on a contextual selection.

History mode starts in compact graph mode. Press `\` to toggle to full graph mode when you want higher topology fidelity, graph continuation rows, wider branch lanes, and distinct ref labels.

## Navigation

`coco ui` shares a chord-driven navigation model with `coco log -i`. Press `g` and then a second key to jump anywhere; `<` or `Esc` pops the navigation stack to where you came from.

```text
g h  history    g c  compose    g b  branches    g t  tags    g z  stash
g s  status     g d  diff                                     <    back
```

Selection state per view is preserved across navigation, and a `›`-separated breadcrumb in the header shows your current path.

For the full navigation reference — chord rules, contextual transitions (`Enter` on a commit, `e`/`c` from status), the interactive command palette (`:`), the `/` global search across views, the help overlay, theming, and accessibility — see [TUI Navigation](https://github.com/gfargo/coco/wiki/TUI-Navigation).

> **v0.34.0 migration:** `g` alone is now a chord prefix — it no longer toggles the graph. The graph toggle moved to `\`.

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
- `Esc` or `<` pops the navigation stack — you'll return to whichever view pushed diff (status or history).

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

## Surface keybindings

For the navigation model (chords, back, palette, search, help, breadcrumb, themes), see [TUI Navigation](https://github.com/gfargo/coco/wiki/TUI-Navigation). The keys below are specific to the surfaces `coco ui` exposes — they're available alongside the global navigation set.

### Within a view

| Key | Action |
|-----|--------|
| `j` / `k`, arrows | Move selection in the active list |
| `PageUp` / `PageDown` | Scroll history / detail / diff |
| `G` | Jump to last visible commit |
| `n` / `N` | Next or previous visible search result |
| `[` / `]` | Previous or next sidebar tab |
| `1`–`5` | Jump to sidebar tab |
| `Enter` | Open the diff for the selected commit (history) or file (status) |
| `Space` | Stage/unstage the selected file or hunk (status/diff) |
| `z` | Revert the selected file or hunk after confirmation |

### Compose

| Key | Action |
|-----|--------|
| `e` | Edit commit compose fields (also pushes compose if you're elsewhere) |
| `c` | Commit staged changes (also pushes compose first so the result lands in view) |
| `Tab` | Switch summary/body fields while editing |
| `Enter` (in editor) | Move from summary to body, or finish body editing |
| `Ctrl+U` (in editor) | Clear the active field |
| `Esc` (in editor) | Leave edit mode |
| `I` | Confirm and generate an AI commit draft |

### Workflow actions

`D` (delete branch), `T` (delete tag), `X` (drop stash), `W` (remove worktree), `A` (abort operation), `M` (AI conflict help), and `C` (create PR) launch workflow actions, gated behind confirmation prompts where destructive. All workflow actions are also reachable from the command palette (`:`).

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
