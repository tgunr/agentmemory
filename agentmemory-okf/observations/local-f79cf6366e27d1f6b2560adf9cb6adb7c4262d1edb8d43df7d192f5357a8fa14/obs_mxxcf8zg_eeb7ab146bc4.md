---
type: discovery
title: Viewed personal-assistant:r5-brief-reminders skill definition
description: skill_view call for plugin:personal-assistant:r5-brief-reminders
resource: agentmemory://observation/obs_mxxcf8zg_eeb7ab146bc4
tags: ["personal-assistant plugin", "R5 brief and reminders", "pa.context / pa.next_action / pa.action_upsert", "native automations", "daily brief / open loops / due items", "discovery"]
timestamp: 2026-12-21T14:01:17.884227+00:00
source: agentmemory
session_id: local-f79cf6366e27d1f6b2560adf9cb6adb7c4262d1edb8d43df7d192f5357a8fa14
importance: 3
confidence: 1
---
# Summary

The agent retrieved the skill definition for personal-assistant:r5-brief-reminders via skill_view. The skill outlines how to generate daily briefs and reminder receipts using PA ledger state, calendar/inbox integrations, and native automation preferences, explicitly avoiding provider transaction tools. This matters because it defines the contract for brief generation and routine activation within the personal-assistant plugin.

## Facts
- Tool: skill_view, input name: plugin:personal-assistant:r5-brief-reminders, status: ok, duration: 130ms
- Skill: personal-assistant:r5-brief-reminders, plugin: personal-assistant, recipe: R5, lazy: true, namespace: personal-assistant
- Purpose: Prepare a daily brief and accepted reminders using native automation suggestions; no provider transaction (no action_prepare/confirm/claim/result)
- Key operations: pa.context retrieves due/trip/source facts; pa.next_action excludes completed Kanban commitments; pa.action_upsert prepares brief/reminder and records proof; pa.automations suggests accepted native routine
- Brief contents: open loops from pa.next_action with loops_only:true, then remaining due items; suppress with [SILENT] only when no open loops, no due items, and nothing useful from sources
- Task ID: cron:a9b330e497a5:47af670df0da40da89c88de894dcf79f

## Concepts
- personal-assistant plugin
- R5 brief and reminders
- pa.context / pa.next_action / pa.action_upsert
- native automations
- daily brief / open loops / due items

_Importance: 3 · Confidence: 1_
