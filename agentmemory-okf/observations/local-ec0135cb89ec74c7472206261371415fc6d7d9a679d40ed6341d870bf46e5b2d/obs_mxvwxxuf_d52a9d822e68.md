---
type: discovery
title: Viewed personal-assistant:r5-brief-reminders skill documentation
description: skill_view for R5 brief and reminders skill in the personal-assistant plugin
resource: agentmemory://observation/obs_mxvwxxuf_d52a9d822e68
tags: ["personal-assistant", "daily brief and reminders", "native automation suggestions", "pa.next_action / pa.context / pa.action_upsert", "R5 recipe", "discovery"]
timestamp: 2026-12-20T14:00:09.863750+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full documentation for personal-assistant:r5-brief-reminders, an R5 recipe skill that generates daily briefs and reminder receipts. It defines how open loops and due items are surfaced, how native automation routines (daily_brief, due_source_check) are enabled via pa.automations, and the constraints around provider transactions and silent replies.

## Facts
- Skill name: personal-assistant:r5-brief-reminders, part of the personal-assistant plugin, recipe R5, lazy: true
- Description: Prepare a daily brief and accepted reminders using native automation suggestions
- Core tools: pa.context retrieves due/trip/source facts; pa.next_action excludes completed Kanban commitments; pa.action_upsert prepares briefs/reminders and records proof; pa.automations suggests accepted native routines
- Routine enablement: save clock via automations preferences (timezone, brief_time) then record acceptance via automations rule (rule_id daily_brief or due_source_check, accepted: true)
- No provider transaction: do not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result for briefs or reminders
- Brief contents: open loops from pa next_action loops_only: true, then due items; reply [SILENT] only when no open loops, no due items, and nothing useful from sources
- Sibling skills include r1-trip, r2-travel-transaction, r4-calendar-meeting, r6-inbox-replies, r8-shopping-services, travel-action-orchestrator, and 20+ others

## Concepts
- personal-assistant
- daily brief and reminders
- native automation suggestions
- pa.next_action / pa.context / pa.action_upsert
- R5 recipe

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 4 · Confidence: 1_
