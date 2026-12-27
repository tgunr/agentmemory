---
type: discovery
title: Viewed personal-assistant:r5-brief-reminders skill definition
description: skill_view returned R5 daily brief and reminder contract
resource: agentmemory://observation/obs_my09end9_3e1dda5d7214
tags: ["personal-assistant plugin", "R5 brief reminders", "pa.context", "pa.next_action", "pa.action_upsert", "daily brief", "open loops", "discovery"]
timestamp: 2026-12-23T15:00:09.549806+00:00
source: agentmemory
session_id: local-549ca28d5045121bb80faeae12578b03fde8ad0851646b5f594e5ddf42691f95
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the definition for personal-assistant:r5-brief-reminders, defining the daily briefing and reminder workflow within the personal-assistant plugin. The skill specifies how to retrieve due/trip facts, construct briefs with open loops and due items, and record suppressed receipts when appropriate.

## Facts
- Tool skill_view successfully returned skill personal-assistant:r5-brief-reminders (41ms, no error)
- Skill is part of personal-assistant plugin, recipe R5, lazy: true
- Uses pa.context, pa.next_action, pa.action_upsert, and pa.automations for briefs and reminders
- No provider transaction; pa.action_prepare, confirm, claim, and result must not be used
- Daily brief lists open loops via pa next_action loops_only: true, then remaining due items
- Suppressed receipt and [SILENT] only when no open loops, no due items, and nothing useful from sources

## Concepts
- personal-assistant plugin
- R5 brief reminders
- pa.context
- pa.next_action
- pa.action_upsert
- daily brief
- open loops

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 3 · Confidence: 1_
