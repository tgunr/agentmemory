---
type: Search
title: Search for slash completion logic
description: Searching for patterns related to slash and handoff completions
resource: agentmemory://observation/obs_mrxfbgns_17cfcc935dc3
tags: ["slash completions", "handoff completions", "frontend-backend integration", "_handoff_completions", "search"]
timestamp: 2026-07-23T11:24:06.036997+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 5
confidence: 1
---
# Summary

The search identified the implementation points for slash completions across the desktop app and the CLI. This links the frontend UI logic in slash.ts to the backend handoff functionality in commands.py.

## Facts
- Found 3 matches for pattern 'slash_completions|get_slash_completions|_handoff_completions'
- Logic exists in TypeScript (frontend) and Python (CLI/backend)
- Match in use-prompt-actions/slash.ts mentions backend _handoff_completions

## Concepts
- slash completions
- handoff completions
- frontend-backend integration
- _handoff_completions

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/slash.ts`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 5 · Confidence: 1_
