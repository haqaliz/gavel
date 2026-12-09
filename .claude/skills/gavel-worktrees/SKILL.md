---
name: gavel-worktrees
description: Isolate parallel work in the Gavel repo using the Claude Code worktree layout. Use when starting a new experiment/task that should not collide with another running Claude session. Covers branch naming, worktree placement under .claude/worktrees, per-worktree uv setup, and cleanup.
allowed-tools: Bash, Read, Write, Edit, Glob
---

# Gavel Worktree Workflow

## When to Use

- Another Claude session is running on a different branch in Gavel.
- You want to run two experiments side by side.
- The primary checkout is dirty and switching branches would mix work.

## Layout

```
/Users/aliz/dev/at/gavel/                                   ← primary (master)
/Users/aliz/dev/at/gavel/.claude/worktrees/experiment-first-pass/
```

Verify ignore status: `git check-ignore -v '.claude/worktrees/'` (keep the trailing slash).

## Branch naming convention

`<type>/<id>/<owner>` — owner is `aliz`.

- `experiment/first-pass/aliz`
- `task/toolchain-setup/aliz`

Worktree dir drops the slashes: `<type>-<id>`.

## The base branch is `master`

Gavel has **no remote configured yet** — this is a brand-new personal research
repo. Branch directly from local `master`:

```bash
git worktree add -b experiment/first-pass/aliz .claude/worktrees/experiment-first-pass master
```

## Creating a worktree

```bash
git worktree add .claude/worktrees/experiment-first-pass experiment/first-pass/aliz
```

## Per-worktree setup (Python core — uv)

```bash
cd .claude/worktrees/experiment-first-pass
uv sync
uv run pytest
```

## Switching between worktrees

```bash
git -C /Users/aliz/dev/at/gavel worktree list
```

## Cleaning up

```bash
git -C /Users/aliz/dev/at/gavel worktree remove .claude/worktrees/experiment-first-pass
git -C /Users/aliz/dev/at/gavel branch -d experiment/first-pass/aliz
```

## Common pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| Branching from anything but `master` | Gavel's base branch is `master` | Use `master` |
| `uv sync` is slow or stalls | Heavy deps (torch etc.) contending with another worktree's install | Let it finish in the foreground; don't assume it's hung |
| `git worktree add` fails: "already checked out" | Branch checked out elsewhere | `git checkout master` there, retry |
