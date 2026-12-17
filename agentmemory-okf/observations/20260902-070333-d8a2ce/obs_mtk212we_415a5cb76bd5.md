---
type: CommandRun
title: Git checkout --ours for specific files
description: Resolving merge conflicts using current branch version
resource: agentmemory://observation/obs_mtk212we_415a5cb76bd5
tags: ["git merge conflict resolution", "git checkout --ours", "commandrun"]
timestamp: 2026-09-02T12:10:31.019589+00:00
source: agentmemory
session_id: 20260902_070333_d8a2ce
importance: 5
confidence: 1
---
# Summary

The agent resolved merge conflicts by selecting the local version (ours) for three specific files across the desktop application and gateway components. This action standardizes the state of these files according to the current branch's implementation.

## Facts
- Command executed: git -C ~/.hermes/hermes-agent checkout --ours
- Updated 3 paths from the index
- Target files: apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts, apps/desktop/src/app/session/hooks/use-session-actions/utils.ts, gateway/platforms/bluebubbles.py

## Concepts
- git merge conflict resolution
- git checkout --ours

## Files
- `apps/desktop/src/app/session/hooks/use-session-actions/resolve-stored-session.test.ts`
- `apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`
- `gateway/platforms/bluebubbles.py`

_Importance: 5 · Confidence: 1_
