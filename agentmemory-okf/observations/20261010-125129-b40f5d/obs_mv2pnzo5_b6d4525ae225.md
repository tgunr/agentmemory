---
type: CommandRun
title: Git stash base ancestor confirmed; stash apply fails, stash shows 4 untracked files
description: Investigating stash 9bd9cd91f0 in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mv2pnzo5_b6d4525ae225
tags: ["git stash apply", "git merge-base --is-ancestor", "git stash commit hash vs stash@{n} reference", "session-context-rail component", "tui_gateway bang command", "commandrun"]
timestamp: 2026-10-10T18:11:44.593380+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

The agent verified that the stash's base commit e0550c97bb is an ancestor of HEAD, so the stash is topologically applicable. However, `git stash apply --index 9bd9cd91f0` rejected the reference as "not a stash-like commit" — likely a stash index vs. commit-hash mismatch or the stash was dropped — while `git show --stat` reveals the stash contains a session-context-rail desktop component, its tests, and a tui_gateway test for bang commands.

## Facts
- Command run in /Users/davec/.hermes/hermes-agent
- git merge-base --is-ancestor e0550c97bb HEAD returned success: stash base e0550c97bb IS an ancestor of HEAD
- git stash apply --index 9bd9cd91f0 failed: "fatal: '9bd9cd91f0' is not a stash-like commit" (60s timeout, output truncated to head -5)
- git checkout -- . run after failed apply to clean working tree
- git show --stat 9bd9cd91f0 lists 4 files, 874 insertions total
- Stash contents include desktop/src/app/shell/session-context-rail.tsx (434 lines), two test files for it (168 and 153 lines), and tests/tui_gateway/test_bang_gateway.py (119 lines)
- Exit code 0 overall

## Concepts
- git stash apply
- git merge-base --is-ancestor
- git stash commit hash vs stash@{n} reference
- session-context-rail component
- tui_gateway bang command

## Files
- `desktop/src/app/shell/session-context-rail.tsx`
- `desktop/src/app/shell/session-context-rail.dom.test.tsx`
- `desktop/src/app/shell/session-context-rail.test.ts`
- `tests/tui_gateway/test_bang_gateway.py`

_Importance: 5 · Confidence: 1_
