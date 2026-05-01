# TUI Navigation

Coco's interactive TUI is keyboard-driven and chord-based. Whether you launch it as `coco ui` or `coco log -i`, every git surface — history, working tree, diffs, commit compose, branches, tags, stash — is reachable from any other surface through a unified navigation model.

This page is the source of truth for that model. The companion pages [`Coco UI`](https://github.com/gfargo/coco/wiki/Coco-UI) and [`Interactive Log TUI`](https://github.com/gfargo/coco/wiki/Interactive-Log-TUI) cover surface-specific actions and command-line flags; everything navigation-related lives here.

## Mental model

- **Views** are top-level destinations. There are seven: `history`, `status`, `diff`, `compose`, `branches`, `tags`, and `stash`.
- **Chords** jump you between views. They start with `g`, followed by a single key (`g h`, `g s`, `g d`, `g c`, `g b`, `g t`, `g z`).
- **The navigation stack** remembers where you came from. Pressing `<` or `Esc` pops back. Going `history → diff → compose → back` returns to diff, then back again returns to history.
- **Selection state survives navigation.** The selected commit, selected branch, selected stash, and current compose draft are all preserved when you jump away and come back.
- **The chrome adapts.** A `›`-separated breadcrumb in the header reflects the navigation stack; the footer's right-side global slot stays the same across views; help and palette read the active view to show the right scope.

## Views and chords

| View | Chord | What it shows |
|------|-------|---------------|
| History | `g h` | Commit graph/list with refs and metadata. `gh` also clears the navigation stack. |
| Status | `g s` | Working-tree files (staged/unstaged/untracked) with stage/unstage/revert. |
| Diff | `g d` | Hunks of the currently-selected commit (from history) or worktree file (from status). |
| Compose | `g c` | Full-screen commit draft editor with summary/body cursors, AI draft, hook feedback. |
| Branches | `g b` | Local branches with divergence info; checkout/delete/create-PR via workflow keys. |
| Tags | `g t` | Tag list. |
| Stash | `g z` | Stash list; apply/drop via workflow keys. *(`g s` is reserved for status, hence `g z`.)* |

`g g` is a separate chord that jumps to the **first commit** in the active history list — it pre-dates the view chords.

## Going back

| Key | Action |
|-----|--------|
| `<` | Pop the navigation stack |
| `Esc` | Same as `<` when in a normal view; also closes filter/help/palette/confirmation modes |

The stack always has at least one frame (the root view), so pressing `<` from the root is a no-op rather than an exit. Use `q` or `Ctrl+C` to quit.

## Contextual transitions

Some keys perform navigation based on what's selected:

| Trigger | Effect |
|---------|--------|
| `Enter` on a commit (history view) | Push diff scoped to that commit. The diff view inherits the selection so `<` returns to the same row. |
| `Enter` on a file (status view) | Push diff scoped to that file. `<` returns to status. |
| `e` from status or diff | Push compose and start editing. From inside compose, `e` toggles edit mode without re-pushing. |
| `c` from status or diff | Push compose and run `createManualCommit` — the result (success or hook output) lands in compose so you can see it. |

## Command palette (`:`)

The palette is an interactive launcher, not a static reference. Press `:` to open it; type to filter, press `Enter` to run.

| Key | Action |
|-----|--------|
| Printable keys | Append to the fuzzy filter |
| `Backspace` / `Delete` | Remove the last filter character |
| `Ctrl+U` | Clear the filter |
| `↑` / `↓`, `Ctrl+P` / `Ctrl+N` | Move the selection cursor (clamped to filtered count) |
| `Enter` | Run the selected command (records as recent, then closes) |
| `Esc` | Close without running |

The palette enumerates every keybinding **plus** every workflow action (`commit`, `delete-branch`, `ai-commit-summary`, etc.). Recently-used items float to the top when the filter is empty; once a query is set, relevance ranking takes over and recent ordering is ignored.

Behind the scenes, palette execution maps each command id to the same events the keystroke would dispatch — palette and keymap stay in sync.

## Search (`/`)

`/` opens filter mode in the active view:

- **History:** ranked fuzzy matching across hash, date, author, message, and refs.
- **Branches:** substring match on branch names and upstreams.
- **Tags:** substring match on tag names and subjects.
- **Stash:** substring match on stash refs and messages.

While filtering, the active view's header shows `N/M` totals plus the filter text (`5/12 local | filter: feat`). `Ctrl+U` clears, `Esc` or `Enter` exits filter mode.

In other views (`diff`, `compose`, `status`), `/` opens filter mode but the surface doesn't currently apply it — typing closes the filter without effect. That's a polish opportunity for a follow-up; track it via the wiki/issue tracker.

## Help overlay (`?`)

Help is grouped into two sections so the right scope is always obvious:

- **Global** — bindings that work from any view or focus (`?`, `:`, `q`, `r`, focus nav, workflow actions, the navigation chords).
- **This view (`<active>`)** — bindings filtered to what makes sense in the current view + focus, with the active view named in the section title so you always know which scope applies.

`Esc` or `?` closes the overlay.

## Footer

The footer has two slots that don't overlap:

- **Contextual** (left, dimmed) — what changes by mode/view/focus, like `↑/↓ files · enter diff · space stage · z revert · e/c compose` in status.
- **Global** (right edge, dimmed) — persistent affordances anchored to the right: `g jump · < back · ? help · : cmds · q quit`.

In special modes (filter / help open / palette open), the global slot trims down (`q quit` always present) since `:` and `?` mean *close* in those contexts.

## Header breadcrumb

The header shows where you are in the navigation stack as a `›`-separated trail:

| Stack | Breadcrumb |
|-------|------------|
| `[history]` | *(empty — no breadcrumb shown at root)* |
| `[history, diff]` | `history › diff` |
| `[status, diff]` | `status › diff` |
| `[history, status, diff]` | `history › status › diff` |

The breadcrumb is purely informational — there's no clickable navigation through it (the TUI is keyboard-only). Use `<` / `Esc` to walk it back.

## Themes and accessibility

- Four theme presets: `default`, `monochrome`, `catppuccin`, `gruvbox`. Set via `--theme <preset>` or `logTui.theme.preset` in `.coco.config.json`.
- `NO_COLOR=1` is honored end-to-end. Borders fall back to the terminal default and color emphasis is dropped without changing layout.
- The chrome uses a small set of unicode glyphs (`›`, `↑/↓`, `·`); layout is ASCII-only so a missing glyph never breaks columns.
- Empty / loading copy is unified across views and points users at the next sensible action — no blank screens.
- The TUI is keyboard-only by design. Every action is reachable from the keymap or `:` palette. Mouse input is not consumed.

## Migration notes (v0.34.0)

The shell architecture landed in v0.34.0 (TUI shell epic, [#747](https://github.com/gfargo/coco/issues/747)). One existing-keybinding change to know about:

> **`g` is now a chord prefix.** Pressing `g` alone no longer toggles the graph immediately — it waits for the second key. The graph toggle moved to **`\`**. This was a deliberate trade: previously `g` did `toggleGraph` as a side effect of starting a `gg` chord, which caused a brief flicker on every `g`-prefixed sequence.

If you had muscle memory for `g`, you can either retrain to `\` or use `:` and search for "graph" to invoke it from the palette.

## Quick reference card

```text
Navigation              Within a view             Modes
  g h  history            j/k, ↑/↓  move            ?    help (toggles)
  g s  status             gg / G    top / bottom    :    palette (toggles)
  g d  diff               n / N     next / prev     /    search (toggles)
  g c  compose            Tab       focus next      Esc  close mode / back
  g b  branches           [/]       sidebar tab     <    back (nav stack)
  g t  tags               1-5       sidebar jump
  g z  stash              \         toggle graph    Quit
                          r         refresh           q, Ctrl+C
```

For surface-specific actions (staging, hunks, commit compose, workflow keys like `D`/`X`/`I`), see the per-view sections in [`Coco UI`](https://github.com/gfargo/coco/wiki/Coco-UI).
