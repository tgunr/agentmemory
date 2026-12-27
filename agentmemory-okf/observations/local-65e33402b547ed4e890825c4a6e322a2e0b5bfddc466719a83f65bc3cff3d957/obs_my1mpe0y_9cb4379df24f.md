---
type: Observation
title: Loaded R5 brief-and-reminders skill (personal-assistant)
description: Skill view succeeded; defines daily brief/reminder workflow and routine setup
resource: agentmemory://observation/obs_my1mpe0y_9cb4379df24f
tags: ["personal-assistant plugin", "R5 brief reminders", "pa.context", "pa.next_action", "pa.action_upsert", "pa.automations", "open loops", "daily brief", "observation"]
timestamp: 2026-12-24T14:00:11.842625+00:00
source: agentmemory
session_id: local-65e33402b547ed4e890825c4a6e322a2e0b5bfddc466719a83f65bc3cff3d957
importance: 2
confidence: 1
---
# Summary

The agent successfully loaded the R5 brief-and-reminders skill from the personal-assistant plugin. The skill defines how to build daily briefs and reminders using pa.context, pa.next_action, pa.action_upsert, and pa.automations, including open-loop reporting, source-gap handling, [SILENT] suppression, and safe routine setup.

## Facts
- Skill personal-assistant:r5-brief-reminders (plugin personal-assistant, recipe R5, lazy: true) prepares a daily brief and accepted reminders using native automation suggestions.
- Workflow: pa.context retrieves relevant due/trip/source facts; pa.next_action excludes completed Kanban commitments; pa.action_upsert prepares the brief or reminder with timing visible; source and calendar state are read through existing integrations; pa.automations suggests an accepted native routine and starts no job at install.
- Brief must list open loops from pa.next_action with loops_only: true, one line each (who owes what, age, chase step due; example: "Cedar hasn't confirmed the tasting menu (2 days); day-2 nudge due."); call a nudge drafted only when next_action shows one in progress, then list remaining non-loop candidates as due items.
- If a source or daily-ops collector cannot be read, state one line like "Calendar and inbox were not read: not connected yet" and still send open loops and due items; never send a brief that only reports a source gap while open loops exist; record a suppressed receipt and reply [SILENT] only when there are no open loops, no due items and nothing useful from sources.
- R5 has no provider transaction; do not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result for a brief or reminder; load personal-assistant:personal-assistant for exact tool argument and state contract.
- Turning on a routine: set it up from the chat that should receive it; if the surface cannot receive pushed messages (CLI or Desktop), ask the owner to continue in that chat and never guess a chat ID; first save their clock via {"operation":"automations","data":{"action":"preferences","changes":{"timezone":"<IANA zone>" ... (output truncated).

## Concepts
- personal-assistant plugin
- R5 brief reminders
- pa.context
- pa.next_action
- pa.action_upsert
- pa.automations
- open loops
- daily brief
- native automation routine
- [SILENT] suppressed receipt
- Kanban commitments
- timezone preferences

_Importance: 2 · Confidence: 1_
