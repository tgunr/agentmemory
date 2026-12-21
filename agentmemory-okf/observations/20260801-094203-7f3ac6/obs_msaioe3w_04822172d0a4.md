---
type: Search
title: Search terminal cwd/session linking in terminals.ts
description: Searched for cwd patterns related to terminal sessions
resource: agentmemory://observation/obs_msaioe3w_04822172d0a4
tags: ["terminal cwd", "session linking", "restoreCwd", "search"]
timestamp: 2026-08-01T15:19:08.278434+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

Searched terminals.ts to understand how terminal working directories relate to sessions. Found that user terminals capture cwd on creation while agent terminals start with empty cwd, and a terminalCwd helper prefers restoreCwd over cwd, with session linking logic keyed on cwd matching.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/terminals.ts for cwd/session patterns
- Found 6 matches across lines 160-239
- Line 160-164: Fresh terminal append captures current cwd once into TerminalEntry
- Lines 191 and 205: Agent terminals created with cwd: '' and kind: 'agent'
- Line 237: terminalCwd() normalizes term.restoreCwd || term.cwd
- Line 239: Comment indicates session ↔ terminal linking based on cwd match

## Concepts
- terminal cwd
- session linking
- restoreCwd

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/right-sidebar/terminal/terminals.ts`

_Importance: 5 · Confidence: 1_
