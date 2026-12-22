---
type: Observation
title: Loaded personal-assistant R5 brief and reminders skill
description: Skill view for the daily brief and reminder recipe R5 in the personal-assistant plugin.
resource: agentmemory://observation/obs_mxxeiyy0_90709fc0f1b4
tags: ["personal assistant skills", "daily brief", "reminders and due items", "native automation routines", "Kanban commitments", "timezone preferences", "observation"]
timestamp: 2026-12-21T15:00:10.728777+00:00
source: agentmemory
session_id: local-700fdf1c94922978f87b244da672666a1d012497ee45233aebd87271e1033741
importance: 4
confidence: 1
---
# Summary

The R5 skill document was loaded to guide a daily brief and due-item review. It defines required content for open loops and due items, rules around source gaps and silent receipts, and constraints on activating native routines without guessing chat IDs. This matters for correct brief generation and reminder automation behavior.

## Facts
- Skill is personal-assistant:r5-brief-reminders, part of the personal-assistant plugin, recipe R5, marked lazy: true.
- Workflow uses pa.context for due, trip and source facts; pa.next_action with loops_only: true to list open ledger loops (who owes what, age, chase step due); pa.action_upsert to prepare the brief or reminder with timing visible; and pa.automations to suggest an accepted native routine.
- R5 has no provider transaction, so pa.action_prepare, pa.action_confirm, pa.action_claim and pa.action_result must not be used for a brief or reminder.
- Every brief must list open loops and remaining non-loop due items; if daily-ops or a source cannot be read, note the gap in one line but still send open loops and due items; never send a brief that only reports a source gap while open loops exist.
- Record a suppressed receipt and reply [SILENT] only when there are no open loops, no due items and nothing useful from the sources; a nudge is described as drafted only when next_action shows one in progress.
- To turn on a routine, set it up from the chat that should receive it; if the surface cannot receive pushed messages (CLI or Desktop), ask the owner to continue in that chat and never guess a chat ID; save the owner timezone via an automations preferences change.

## Concepts
- personal assistant skills
- daily brief
- reminders and due items
- native automation routines
- Kanban commitments
- timezone preferences

_Importance: 4 · Confidence: 1_
