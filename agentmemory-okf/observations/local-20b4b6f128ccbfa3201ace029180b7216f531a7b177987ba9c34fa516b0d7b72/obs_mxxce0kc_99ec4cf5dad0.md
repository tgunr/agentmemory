---
type: Observation
title: Viewed personal-assistant:r5-brief-reminders skill metadata
description: skill_view returned skill documentation for daily briefs and reminders
resource: agentmemory://observation/obs_mxxce0kc_99ec4cf5dad0
tags: ["personal-assistant plugin", "daily brief and reminders", "pa.context / pa.next_action / pa.action_upsert", "open loops and due items", "native automation routine activation", "observation"]
timestamp: 2026-12-21T14:00:20.316079+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the metadata and documentation for personal-assistant:r5-brief-reminders. The skill defines the contract for generating daily briefs and accepted reminders, including how to read open loops and due items, when to suppress notifications with [SILENT], and how to activate native automation routines from a capable chat surface.

## Facts
- Skill name: personal-assistant:r5-brief-reminders, part of the personal-assistant plugin
- Uses pa.context, pa.next_action, pa.action_upsert, and pa.automations for briefs and reminders
- No provider transaction; pa.action_prepare, pa.action_confirm, pa.action_claim, pa.action_result must not be used
- Daily brief lists open loops from pa next_action with loops_only: true, then due items
- Suppressed receipt with [SILENT] only when no open loops, no due items, and nothing useful from sources
- Routine activation must be set up from the chat that receives messages; CLI/Desktop cannot receive pushed messages

## Concepts
- personal-assistant plugin
- daily brief and reminders
- pa.context / pa.next_action / pa.action_upsert
- open loops and due items
- native automation routine activation

_Importance: 4 · Confidence: 1_
