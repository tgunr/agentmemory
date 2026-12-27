---
type: FileRead
title: Read server.py slash command completion and skill usage lookup code
description: Lines 13340-13419 of tui_gateway/server.py
resource: agentmemory://observation/obs_mt33zmow_7e327e500a9a
tags: ["slash command routing", "skill usage tracking", "completion ranking", "fileread"]
timestamp: 2026-08-21T15:33:17.592389+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

Read a section of tui_gateway/server.py defining pending-input and worker-blocked slash command sets, the skill usage lookup helper, and the start of slash completion ranking logic. These support routing slash commands and presenting ranked skill completions in the TUI.

## Facts
- _PENDING_INPUT_COMMANDS frozenset includes: retry, queue, q, steer, plan, goal, loop, proactive, moa, undo, learn, init, compress, compact
- _WORKER_BLOCKED_COMMANDS frozenset contains "snapshot" and "snap"
- _skill_usage_lookup builds usage and origin callables for the skill-command catalog, reading sidecar files
- usage returns activity_count from records; origin returns "hub", "bundled", or "local" (agent)
- Any failure in _skill_usage_lookup degrades to zero usage and "local" origin
- _SLASH_COMPLETION_LIMIT = 30
- _rank_slash_completions ranks and bounds slash completions given usage, origin_of, browsing flag

## Concepts
- slash command routing
- skill usage tracking
- completion ranking

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 2 · Confidence: 1_
