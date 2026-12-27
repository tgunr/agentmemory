---
type: FileRead
title: Viewed personal-assistant:r5-brief-reminders skill
description: Recipe R5 for daily brief and reminder preparation
resource: agentmemory://observation/obs_mxytziw2_46cba6a9bc2a
tags: ["daily brief", "reminder automation", "open loops", "pa.next_action", "native routine", "fileread"]
timestamp: 2026-12-22T15:00:43.490859+00:00
source: agentmemory
session_id: local-986b33ced2fd1aa7dfac5ba6311a731e779054f790730a6b3263ec6e6c7b10f9
importance: 4
confidence: 1
---
# Summary

The r5-brief-reminders skill was loaded to prepare a daily brief and accepted reminders. It defines the R5 recipe: gather due/trip/source facts, prepare briefs or reminders via pa.action_upsert, suggest native routines via pa.automations, and emit open loops plus due items while avoiding duplicate notifications.

## Facts
- Skill personal-assistant:r5-brief-reminders, recipe R5, namespace personal-assistant, lazy: true
- Purpose: prepare a daily brief and accepted reminders using native automation suggestions
- Workflow: pa.context retrieves due/trip/source facts; pa.next_action excludes completed Kanban commitments; pa.action_upsert prepares brief/reminder with timing; read source and calendar via integrations; pa.automations suggests an accepted native routine (no job starts at install)
- Every brief lists open loops from pa.next_action with loops_only:true (who owes what, age, chase step due), then non-loop due items
- If a source cannot be read, state it in one line but still send open loops and due items; never send a brief that only reports a source gap while open loops exist
- Record a suppressed receipt and reply [SILENT] only when there are no open loops, no due items, and nothing useful from sources
- R5 has no provider transaction; do not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result
- Turning on a routine must be done from the chat that should receive it; CLI/Desktop cannot receive pushed messages, so ask owner to continue in that chat; never guess a chat ID
- Exact tool argument/state contract lives in personal-assistant:personal-assistant

## Concepts
- daily brief
- reminder automation
- open loops
- pa.next_action
- native routine

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 4 · Confidence: 1_
