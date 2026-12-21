---
type: CommandRun
title: Reviewed cli.py worktree cleanup diff
description: git diff -- cli.py in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mto4noah_50727499fb4e
tags: ["git worktree lifecycle", "worktree cleanup on exit", "unpushed commits", "shallow clone limitations", "Windows path normalization", "Python subprocess and pathlib", "commandrun"]
timestamp: 2026-09-05T08:35:09.108348+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 7
confidence: 1
---
# Summary

The agent inspected the uncommitted cli.py diff to understand changes to worktree lifecycle handling. The diff consolidates cleanup into `_cleanup_worktree`, removes older path-normalization and failed-add helpers, and preserves worktrees that contain unpushed commits or are in shallow clones.

## Facts
- The terminal command `git diff -- cli.py | sed -n '1,220p'` produced a combined diff (`diff --cc`) for cli.py in the hermes-agent repository.
- The diff removes `_normalize_git_bash_path`, which converted Git Bash/MSYS paths such as `/c/...`, `/cygdrive/c/...`, and `/mnt/c/...` to native Windows drive paths on win32, and removes `_git_repo_root`, which ran `git rev-parse --show-toplevel` through that normalizer.
- It also removes `_path_is_within_root` and `_cleanup_failed_worktree_add`, which had handled path containment and failed/timed-out `git worktree add` cleanup.
- A new `_cleanup_worktree(info: Dict[str, str] = None)` is added; when info is omitted it uses `_active_worktree`, and it returns early if no active worktree exists or the worktree path does not exist.
- `_cleanup_worktree` checks `_worktree_has_unpushed_commits(wt_path, timeout=10)` and `_repo_is_shallow(repo_root)`; with unpushed commits in a normal clone it keeps the worktree, prints a warning, and suggests manual `git worktree remove --force {wt_path}`.
- For a shallow clone it keeps the worktree, prints a warning that the push state cannot be verified, and notes that the next `hermes -w` session deepens the clone and prunes merged worktrees automatically.
- Before removal the diff calls `git worktree unlock` on the worktree path, described as fail-soft so an existing creation lock does not block cleanup; the displayed diff is truncated after that point.

## Concepts
- git worktree lifecycle
- worktree cleanup on exit
- unpushed commits
- shallow clone limitations
- Windows path normalization
- Python subprocess and pathlib

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 7 · Confidence: 1_
