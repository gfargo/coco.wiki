# Worktree And Parallel Agent Workspaces

This page designs future Coco workflows for managing multiple local worktrees and parallel
agent tasks from one command surface.

## Goals

- Show active worktrees, branches, base refs, dirty state, and ahead/behind counts.
- Create, remove, and sync worktrees safely.
- Make parallel feature work visible without requiring multiple terminal sessions.
- Provide agent-friendly machine-readable status output.
- Integrate issue and pull request metadata where available.
- Support future AI handoff and summary workflows.

## Proposed Commands

```bash
coco workspace list
coco workspace status
coco workspace create <branch> --base main
coco workspace remove <branch>
coco workspace sync
coco workspace summarize
```

`workspace` is broader than `worktree`, but the first implementation should use native Git
worktrees. Virtual branch lanes can be explored later.

## Local Data Sources

The baseline should require no provider API calls:

- `git worktree list --porcelain`
- `git status --porcelain=v2 --branch`
- `git rev-list --left-right --count <base>...<branch>`
- `git branch --format`
- `git remote -v`

Provider metadata should be optional and layered on top:

- GitHub issues and pull requests through `gh`
- Linear issues when configured
- remote branch review status where available

## Workspace Status Model

```ts
interface WorkspaceStatus {
  path: string
  branch: string
  head: string
  baseRef?: string
  dirty: boolean
  staged: number
  unstaged: number
  untracked: number
  ahead?: number
  behind?: number
  issue?: string
  pullRequest?: string
}
```

This model should support both table output and JSON output:

```bash
coco workspace status --json
```

JSON output is important for agents and automation.

## Safety Rules

- Refuse to remove dirty worktrees unless `--force` is provided.
- Refuse to create a worktree at a non-empty path.
- Detect branch already checked out in another worktree.
- Show clear recovery instructions when sync or remove fails.
- Keep destructive actions interactive by default.

## Agent Handoff Ideas

Future commands can make parallel AI workflows easier:

```bash
coco workspace summarize --all
coco workspace handoff --branch feature/foo
coco workspace pr --branch feature/foo --base main
```

The summary should include:

- current branch purpose inferred from commits and diffs
- dirty files
- test status if known
- open risks and next steps
- linked issue or PR

## Interactive UI Notes

Inside the future Git UI, workspaces should become a top-level navigation surface:

- workspace list with dirty/ahead/behind indicators
- branch and remote status
- current task summary
- quick actions for pull, push, open PR, remove, and summarize

This would give Coco a terminal-first answer to modern multi-branch workflows.

## Open Questions

- Should the command name be `workspace`, `worktree`, or both with aliases?
- Should Coco store base refs in config, infer them from upstreams, or both?
- How much provider metadata should be cached locally?
- Should workspaces integrate with future background agents or stay command-driven first?
