# AI-Assisted Merge Conflict Resolution

This page designs a future Coco workflow for conflict triage and assisted resolution.
The goal is to reduce merge and rebase friction while keeping the developer in control.

## Goals

- Detect when a repository is in merge, rebase, cherry-pick, or revert conflict state.
- Parse conflicted files into base, current, and incoming sections.
- Explain what each side appears to be trying to do.
- Propose one or more resolutions with confidence, risk notes, and affected behavior.
- Let the user apply, edit, or skip each suggested resolution.
- Fail closed when the conflict cannot be parsed or the patch no longer applies.

## Non-Goals

- Blindly rewriting conflicted files without user review.
- Replacing normal editor-based conflict resolution.
- Resolving binary conflicts.
- Hiding risk behind a single "fix all" action.

## Proposed Commands

```bash
coco conflict status
coco conflict explain
coco conflict resolve --plan
coco conflict resolve --apply
```

`status` should be local-only and fast. It reports the active operation, conflicted files,
and whether each file is text, binary, deleted, renamed, or too large for safe analysis.

`explain` summarizes conflicts without writing files. It should work with stdout first and
eventually become a panel inside the interactive Git UI.

`resolve --plan` asks the configured model for proposed resolutions and writes no changes.

`resolve --apply` applies one selected resolution at a time after showing the proposed patch.

## Data Model

Each conflict should become structured input before any remote model call:

```ts
interface ConflictFile {
  path: string
  status: 'both-modified' | 'deleted-by-us' | 'deleted-by-them' | 'both-added' | 'renamed'
  sections: ConflictSection[]
  isBinary: boolean
  tokenEstimate: number
}

interface ConflictSection {
  id: string
  base?: string
  current: string
  incoming: string
  startLine: number
  endLine: number
}
```

The parser should use Git state where possible:

- `git status --porcelain=v2`
- `git diff --name-only --diff-filter=U`
- `git show :1:path`, `:2:path`, and `:3:path` for base/current/incoming stages

Using index stages is safer than relying only on conflict markers in the working tree.

## Prompt Strategy

Conflict prompts should be narrow:

- one file or one conflict section at a time by default
- include surrounding context only when needed
- ask for a structured resolution object and patch
- include explicit risk and confidence fields
- route through a review or large-diff dynamic model profile for complex conflicts

The model should not receive unrelated files unless the user requests broader context.

## Apply Strategy

Apply mode should:

1. Re-read the conflict state immediately before applying.
2. Validate that the selected conflict section still matches the working tree.
3. Generate a normal patch.
4. Apply the patch to the working tree.
5. Leave the file unstaged unless the user explicitly stages it.
6. Show `git diff --check` failures and stop.

The first implementation should avoid automatically running `git add` because resolving a
conflict can require test or build validation before staging.

## Test Plan

Use temp Git repositories with deterministic conflict fixtures:

- same-line text edits
- adjacent-line edits that Git marks as one conflict
- delete-vs-edit conflicts
- rename-vs-edit conflicts
- both-added files
- conflicts during merge and rebase
- stale plan apply attempts

Tests should mock model calls and assert parser/apply behavior without requiring provider keys.

## UI Notes

In the interactive Git UI, conflicts should appear as a dedicated mode:

- left pane: conflicted files
- center pane: current/incoming/base comparison
- right pane: explanation, risks, and proposed resolutions
- actions: apply patch, open editor, mark skipped, stage resolved file

Conflict resolution is high risk, so the UI should optimize for reviewability instead of speed.
