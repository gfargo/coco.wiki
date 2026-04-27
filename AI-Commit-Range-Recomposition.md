# AI Commit Range Recomposition

This page designs a future Coco workflow for turning messy local commit history into a
cleaner, reviewable sequence before opening a pull request.

## Goals

- Select a contiguous commit range.
- Analyze commit messages, diffs, file overlap, and dependency order.
- Propose a cleaner commit sequence.
- Keep plan mode non-mutating.
- Add safe apply mode only after the plan format and tests are stable.
- Preserve developer review and recovery paths.

## Relationship To Commit Split

`coco commit split` works before commits exist: it splits staged changes into coherent commits.

Commit range recomposition works after commits exist: it helps reshape a branch that already
contains messy or overlapping commits.

The two features should share concepts where possible:

- group title and body generation
- file and hunk inventory
- validation that every change is represented exactly once
- fail-closed apply behavior
- prompt budget and diff condensation utilities

## Proposed Commands

```bash
coco history plan --base main
coco history plan --range main..HEAD
coco history apply --plan .coco/history-plan.json
```

Names are provisional. `history` is broad enough for future amend, fixup, autosquash, and
range review workflows.

## Plan Mode

Plan mode should:

1. Resolve the commit range.
2. Collect commit metadata and diffs.
3. Condense large diffs with the existing diff summarization pipeline.
4. Build a change graph based on file overlap and likely dependency order.
5. Ask the model for a proposed sequence.
6. Validate that all original commits or changes are represented.
7. Print a human-readable plan and optionally write a JSON plan file.

Plan mode must not run rebase, reset, cherry-pick, or commit.

## Plan Format

```ts
interface HistoryRecompositionPlan {
  baseRef: string
  headRef: string
  originalCommits: OriginalCommit[]
  proposedCommits: ProposedCommit[]
  warnings: string[]
}

interface ProposedCommit {
  title: string
  body?: string
  sourceCommits: string[]
  rationale: string
  risk: 'low' | 'medium' | 'high'
}
```

The first version can group by source commits. A later version can use patch-id or hunk-level
tracking if we need finer reconstruction.

## Apply Strategy

Apply mode should be conservative:

- require a clean working tree
- create a backup branch before mutation
- use an explicit plan file
- prefer `git rebase --rebase-merges` or cherry-pick mechanics over manual patch synthesis
- stop on first conflict and print recovery instructions
- never drop commits unless the validated plan proves their changes are represented elsewhere

For v1, shipping plan-only behavior may be enough. Apply mode should wait until temp-repo
fixtures cover conflict, empty commit, rename, and dependency-order cases.

## Test Plan

Use temp Git repositories with branch histories that include:

- fixup commits
- mixed feature and test commits
- dependency-order constraints
- repeated edits to the same file
- renames
- generated files that should be ignored
- merge commits in the selected range

Provider calls should be mocked. Tests should validate range selection, metadata extraction,
plan validation, and recovery behavior.

## Interactive UI Notes

Inside the future Git UI, this should look like a history cleanup workspace:

- left pane: original commits
- center pane: proposed sequence
- right pane: selected commit diff and rationale
- actions: accept group, edit title/body, split group, merge groups, export plan

The most valuable first release is a trustworthy plan that helps the developer decide how to
manually clean a branch.
