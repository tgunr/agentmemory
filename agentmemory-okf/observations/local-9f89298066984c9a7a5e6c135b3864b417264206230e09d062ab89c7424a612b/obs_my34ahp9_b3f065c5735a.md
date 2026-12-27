---
type: CommandRun
title: pa next_action returned empty candidate list
description: Tool call to pa with loops_only=true and limit=3
resource: agentmemory://observation/obs_my34ahp9_b3f065c5735a
tags: ["task queue / action scheduler", "Hermes Kanban", "loops_only filter", "commandrun"]
timestamp: 2026-12-25T15:00:16.029215+00:00
source: agentmemory
session_id: local-9f89298066984c9a7a5e6c135b3864b417264206230e09d062ab89c7424a612b
importance: 2
confidence: 1
---
# Summary

A post_tool_call hook fired after executing the pa tool with operation next_action. The query returned zero candidates with count and total both at 0, indicating no pending actions matched the filters. The call completed successfully in 4ms with no errors.

## Facts
- Tool name: pa, operation: next_action
- Input: limit=3, loops_only=true
- Output: candidates array empty, count=0, total=0
- Status: ok, duration_ms: 4, no error
- Task ID: cron:d83aeb5238b5:1982727d882c4ed6b98c125431b30ca9
- Commitment authority: native Hermes Kanban

## Concepts
- task queue / action scheduler
- Hermes Kanban
- loops_only filter

_Importance: 2 · Confidence: 1_
