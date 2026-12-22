---
type: CommandRun
title: Git status and stash inspection in hermes-agent repo
description: Ran git status, stash list/reflog, and diffstat in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxiw8il3_1861f540d56c
tags: ["git status", "git stash", "git diffstat", "hermes-agent", "commandrun"]
timestamp: 2026-12-11T11:19:23.415921+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the git state of the hermes-agent repository, revealing an unstaged edit to use-statusbar-items.tsx and a single autostash entry from November 23, 2026. No staged changes were present.

## Facts
- Working tree has one unstaged modification: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Diffstat shows 1 file changed, 10 insertions(+), 2 deletions(-)
- One stash entry exists: stash@{0}: On main: hermes-update-autostash-20261123-124243
- Stash reflog shows commit 6c850cb113 for stash@{0}
- No staged changes; exit code 0, no errors

## Concepts
- git status
- git stash
- git diffstat
- hermes-agent

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
