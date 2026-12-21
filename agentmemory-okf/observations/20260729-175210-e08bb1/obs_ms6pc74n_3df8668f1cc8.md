---
type: CommandRun
title: Inspected touchSessionActivity in session.ts from commit 7d5b92cdf
description: Git show of desktop session store history
resource: agentmemory://observation/obs_ms6pc74n_3df8668f1cc8
tags: ["session state management", "tip rotation", "lineage root id", "touchSessionActivity", "commandrun"]
timestamp: 2026-07-29T23:14:32.082906+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 3
confidence: 1
---
# Summary

The agent inspected a historical version of the session store to understand how touchSessionActivity works and how session merging handles lineage root IDs during tip rotation. The function marks session activity on user send before stream resolution, and the merge logic ensures activity bumps aren't dropped when the live session ID changes mid-turn.

## Facts
- Commit hash: 7d5b92cdf
- File: apps/desktop/src/store/session.ts
- Function touchSessionActivity defined at line 276
- Parameters: sessionId (string | null | undefined), options?: { at?: number; preview?: string }
- Purpose: raises a session in recents on user send before stream/turn resolve
- Session merge logic at lines 236-243 carries activity/title across lineage root id during tip rotation

## Concepts
- session state management
- tip rotation
- lineage root id
- touchSessionActivity

## Files
- `~/.hermes/hermes-agent/apps/desktop/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
