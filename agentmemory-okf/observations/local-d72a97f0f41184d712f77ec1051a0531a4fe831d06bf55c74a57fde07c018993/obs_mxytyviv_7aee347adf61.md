---
type: FileRead
title: Viewed personal-assistant:r5-brief-reminders skill definition
description: skill_view returned R5 skill documentation for daily briefs and reminders
resource: agentmemory://observation/obs_mxytyviv_7aee347adf61
tags: ["personal-assistant plugin", "R5 recipe", "daily brief", "reminders", "pa.context", "pa.next_action", "pa.action_upsert", "automations", "fileread"]
timestamp: 2026-12-22T15:00:13.207919+00:00
source: agentmemory
session_id: local-d72a97f0f41184d712f77ec1051a0531a4fe831d06bf55c74a57fde07c018993
importance: 4
confidence: 1
---
# Summary

The agent retrieved the skill definition for personal-assistant:r5-brief-reminders via skill_view. The documentation defines how the R5 personal assistant skill builds daily briefs and reminders using pa.* state tools without provider transactions, and specifies that routines can only be activated from chat surfaces able to receive pushed messages.

## Facts
- Skill personal-assistant:r5-brief-reminders is part of the personal-assistant plugin, Recipe R5, lazy: true
- Retrieved via skill_view as task cron:d83aeb5238b5:625fee698b924e0cb0bed17a545a5736, status ok, 30ms duration
- Uses pa.context, pa.next_action, pa.action_upsert, and pa.automations to prepare daily briefs and reminders
- Daily brief lists open loops (who owes what, age, chase step) and remaining due items; source gaps are reported in one line if applicable
- No provider transaction: pa.action_prepare, pa.action_confirm, pa.action_claim, and pa.action_result must not be used for briefs or reminders
- Routine activation saves timezone/clock preferences; pushed messages cannot go to CLI or Desktop, so owner must continue in a compatible chat

## Concepts
- personal-assistant plugin
- R5 recipe
- daily brief
- reminders
- pa.context
- pa.next_action
- pa.action_upsert
- automations

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 4 · Confidence: 1_
