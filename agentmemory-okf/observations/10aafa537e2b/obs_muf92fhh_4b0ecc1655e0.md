---
type: Observation
title: Update memory: hermes-agent worktree and quick commands
description: Post-tool memory update replacing two entries
resource: agentmemory://observation/obs_muf92fhh_4b0ecc1655e0
tags: ["git worktree", "pre-commit hook", "quick commands", "optimize.py", "bang shell", "hermes CLI", "observation"]
timestamp: 2026-09-24T08:08:22.754060+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 6
confidence: 1
---
# Summary

Two memory entries were replaced to correct stale operational notes: commits on the hermes-agent `main` worktree are allowed and `/shell` should not be re-added (use the `!cmd` bang shell instead), while quick-command and optimize.py apply behavior was clarified.

## Facts
- hermes-agent (~/.hermes/hermes-agent) is a submodule worktree; checkout is usually `main` tracking tg/main; the origin-block pre-commit hook does NOT fire there, so commits are OK.
- `local` is a stale personal fork; June-15 /shell (cab55c2b83) exists only on local-old-2026-08-02 and is superseded by `!cmd` bang shell (hermes_cli/bang_shell.py) — do not re-add /shell.
- Dispatcher expands only `$1`/`$@`; `/apply` = optimize.py --apply-last (applies, not dry-run) and `/apply-show` = --last (safe).
- Quick commands are added via `hermes config set quick_commands.<n>.*`; the patch tool refuses config.yaml.

## Concepts
- git worktree
- pre-commit hook
- quick commands
- optimize.py
- bang shell
- hermes CLI

## Files
- `~/.hermes/hermes-agent`
- `hermes_cli/bang_shell.py`

_Importance: 6 · Confidence: 1_
