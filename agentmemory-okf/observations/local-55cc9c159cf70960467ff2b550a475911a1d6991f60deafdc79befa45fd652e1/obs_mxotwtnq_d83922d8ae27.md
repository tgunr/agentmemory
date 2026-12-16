---
type: discovery
title: Skill Discovery: personal-assistant:r5-brief-reminders
description: Inspecting the R5 brief and reminders skill definition
resource: agentmemory://observation/obs_mxotwtnq_d83922d8ae27
tags: ["personal-assistant", "daily brief", "automation routine", "Kanban commitments", "state contract", "discovery"]
timestamp: 2026-12-15T15:00:55.718262+00:00
source: agentmemory
session_id: local-55cc9c159cf70960467ff2b550a475911a1d6991f60deafdc79befa45fd652e1
importance: 5
confidence: 1
---
# Summary

The agent explored the 'personal-assistant' plugin to understand the R5 brief and reminders capability. This reveals the specific tool usage patterns, expected outcomes, and required state contracts for generating daily briefs and managing reminders.

## Facts
- Skill Name: personal-assistant:r5-brief-reminders
- Purpose: Prepares a daily brief and accepted reminders using native automation suggestions.
- Logic: Uses `pa.context` for facts and `pa.next_action` for commitments.
- Output Requirement: Lists open loops (who owes what) and non-loop candidates from `pa.next_action`.
- Error Handling: If sources (calendar/inbox) fail, report the gap but still list open loops/due items.
- Constraints: R5 has no provider transaction; avoid using `pa.action_prepare`, `confirm`, `claim`, or `result`.

## Concepts
- personal-assistant
- daily brief
- automation routine
- Kanban commitments
- state contract

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 5 · Confidence: 1_
