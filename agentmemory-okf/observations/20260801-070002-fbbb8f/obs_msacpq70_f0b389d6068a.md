---
type: CommandRun
title: Search for startSessionInWorkspace usage
description: Grep results for session management patterns in store directory
resource: agentmemory://observation/obs_msacpq70_f0b389d6068a
tags: ["session management", "workspace targeting", "state management", "cwd attachment", "commandrun"]
timestamp: 2026-08-01T12:32:13.016221+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

The user searched for usages of the 'startSessionInWorkspace' function within the desktop store directory. The results identify its involvement in workspace target setting and working directory attachment within the projects and session stores.

## Facts
- startSessionInWorkspace is referenced in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts at line 280
- startSessionInWorkspace is referenced in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts at line 589
- The function relates to setting workspace targets and attaching project/worktree cwd directly

## Concepts
- session management
- workspace targeting
- state management
- cwd attachment

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 4 · Confidence: 1_
