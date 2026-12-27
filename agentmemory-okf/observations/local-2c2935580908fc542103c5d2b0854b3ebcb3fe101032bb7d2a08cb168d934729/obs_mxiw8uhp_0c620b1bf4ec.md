---
type: CommandRun
title: Git stash vs worktree diff comparison shows mismatch
description: Ran in ~/.hermes/hermes-agent to verify stash@{0} against current worktree
resource: agentmemory://observation/obs_mxiw8uhp_0c620b1bf4ec
tags: ["git stash", "git diff", "バージョン管理比較", "commandrun"]
timestamp: 2026-12-11T11:19:38.845063+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A verification command compared the current git worktree diff against stash@{0} in the hermes-agent repository. The outputs differed, indicating the working tree has diverged from the stash captured on 2026-11-23. The stash contains changes across 5 files totaling 99 insertions and 49 deletions.

## Facts
- Command compared git stash show -p stash@{0} with git diff using process substitution diff
- Result: differs from stash@{0} — current worktree is not identical to stash@{0}
- Stash@{0} stat: 5 files changed, 99 insertions(+), 49 deletions(-)
- Stash@{0} files: .envrc, use-statusbar-items.test.tsx, use-statusbar-items.tsx, statusbar-controls.tsx, pm/lock.json
- Stash date: 2026-11-23 06:42:44 -0600, message: "On main: hermes-update-autostash-20261123-124243"
- Command duration 655ms, exit code 0, no error

## Concepts
- git stash
- git diff
- バージョン管理比較

## Files
- `/tmp/hermes-verify-stash.patch`
- `/tmp/hermes-verify-worktree.patch`

_Importance: 5 · Confidence: 1_
