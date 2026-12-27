---
type: CommandRun
title: Session contract methods and desktop store listing
description: Inspected tui_gateway session contracts and apps/desktop/src/store/ contents
resource: agentmemory://observation/obs_mvuh6f04_6b22f21695de
tags: ["session lifecycle", "RPC method contracts", "Redux store", "desktop store", "commandrun"]
timestamp: 2026-10-30T04:31:40.657653+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Agent ran a terminal command to inspect session lifecycle RPC contract definitions and enumerate the desktop Redux store directory. This helps understand session management patterns (archive, workspace move, cwd change, close) and the structure of desktop store modules for potential feature work or refactoring.

## Facts
- Viewed lines 340-400 of tui_gateway/contracts/sessions.py showing session.archive, session.workspace.move, session.cwd.set, and session.close RPC method contracts
- SessionArchiveParams uses session_id/session_key aliases with archived bool and optional profile
- SessionWorkspaceMoveResult returns cwd, branch, and git_repo_root
- SessionCloseResult includes closed bool and optional out-of-band messages list
- apps/desktop/src/store/ contains ~50 files including active-work.ts, agent-plugins.ts, approval-mode.ts, billing-block.ts, composer.ts, compaction.ts, and their corresponding .test.ts files

## Concepts
- session lifecycle
- RPC method contracts
- Redux store
- desktop store

## Files
- `tui_gateway/contracts/sessions.py`
- `apps/desktop/src/store/`

_Importance: 4 · Confidence: 1_
