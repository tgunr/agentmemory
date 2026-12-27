---
type: CommandRun
title: View personal-assistant:r5-brief-reminders skill
description: skill_view call returned successfully in 461ms
resource: agentmemory://observation/obs_my07a7hm_a50bd1de4494
tags: ["personal-assistant plugin", "daily brief", "reminder automation", "pa.context", "pa.next_action", "pa.action_upsert", "pa.automations", "R5 recipe", "commandrun"]
timestamp: 2026-12-23T14:00:43.114726+00:00
source: agentmemory
session_id: local-575af686f56830dabcb3ccb6bd0d47ff8eb3ba813bfc96bd7e312f678eae890f
importance: 3
confidence: 1
---
# Summary

A skill_view call retrieved the r5-brief-reminders skill definition from the personal-assistant plugin. The skill describes how to generate daily briefs and reminders using pa.context, pa.next_action, and pa.action_upsert, with native automation suggestions via pa.automations. It explicitly excludes provider transaction actions and contains guidance for turning on routines and handling silent receipts.

## Facts
- Tool: skill_view, name: personal-assistant:r5-brief-reminders, status: ok, duration_ms: 461
- Skill is part of the 'personal-assistant' plugin, recipe R5, lazy: true
- Prepares daily brief and accepted reminders using native automation suggestions
- Uses pa.context, pa.next_action, pa.action_upsert, and pa.automations
- R5 has no provider transaction; do not use pa.action_prepare, pa.action_confirm, pa.action_claim, or pa.action_result
- Includes routine setup instructions and `[SILENT]` reply conditions when no open loops/due items exist

## Concepts
- personal-assistant plugin
- daily brief
- reminder automation
- pa.context
- pa.next_action
- pa.action_upsert
- pa.automations
- R5 recipe

_Importance: 3 · Confidence: 1_
