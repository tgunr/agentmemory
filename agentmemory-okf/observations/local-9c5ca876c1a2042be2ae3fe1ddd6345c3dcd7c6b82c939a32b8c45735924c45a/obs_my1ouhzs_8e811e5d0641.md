---
type: FileRead
title: Loaded personal-assistant:r5-brief-reminders skill definition
description: R5 recipe for daily brief and reminder preparation
resource: agentmemory://observation/obs_my1ouhzs_8e811e5d0641
tags: ["daily brief", "reminder automation", "open loops", "pa.next_action", "suppressed receipt", "fileread"]
timestamp: 2026-12-24T15:00:09.496834+00:00
source: agentmemory
session_id: local-9c5ca876c1a2042be2ae3fe1ddd6345c3dcd7c6b82c939a32b8c45735924c45a
importance: 5
confidence: 1
---
# Summary

The skill_view call retrieved the R5 brief and reminders recipe, which defines how to prepare a daily brief: read open loops and due items via pa.next_action, record via pa.action_upsert, and optionally suggest native automations. It specifies that source gaps must still be reported alongside open loops and that a silent suppressed receipt is only valid when nothing is actionable.

## Facts
- skill_view returned success for personal-assistant:r5-brief-reminders
- Skill is part of the personal-assistant plugin; recipe R5; lazy-loaded
- Daily brief lists open loops from pa next_action with loops_only true, then non-loop due items
- Uses pa.context, pa.next_action, pa.action_upsert, pa.automations; no pa.action_prepare/confirm/claim/result for briefs
- Suppressed receipt and [SILENT] reply only when no open loops, no due items, nothing useful from sources
- Scheduled notification receipts use a defined contract; no duplicate notifications

## Concepts
- daily brief
- reminder automation
- open loops
- pa.next_action
- suppressed receipt

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 5 · Confidence: 1_
