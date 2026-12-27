---
type: CommandRun
title: skill_view retrieved personal-assistant:r5-brief-reminders documentation
description: Post-tool-call hook output showing skill contract for daily briefs and reminders
resource: agentmemory://observation/obs_mxyrurv3_a80d73bbfad2
tags: ["personal-assistant plugin", "R5 brief reminders", "pa.context", "pa.next_action", "pa.action_upsert", "skill_view", "commandrun"]
timestamp: 2026-12-22T14:01:02.607101+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 3
confidence: 1
---
# Summary

A skill_view call fetched the documentation for personal-assistant:r5-brief-reminders, which defines how to prepare daily briefs and accepted reminders using pa.context, pa.next_action, and pa.action_upsert. The skill excludes completed Kanban commitments, lists open loops and due items, and suppresses receipts with [SILENT] only when nothing is pending. R5 explicitly prohibits provider transaction actions, distinguishing it from other personal-assistant skills.

## Facts
- Tool skill_view invoked with name personal-assistant:r5-brief-reminders
- Call duration 703ms, status ok, no error
- Skill is part of personal-assistant plugin, recipe R5, lazy: true
- R5 has no provider transaction; pa.action_prepare/confirm/claim/result must not be used
- Sibling skills include agent-wallet-payments, daily-ops, follow-through, r4-calendar-meeting, r6-inbox-replies, and many others
- Turning on routines requires a chat surface that can receive pushed messages; CLI/Desktop cannot

## Concepts
- personal-assistant plugin
- R5 brief reminders
- pa.context
- pa.next_action
- pa.action_upsert
- skill_view

## Files
- `personal-assistant:r5-brief-reminders`

_Importance: 3 · Confidence: 1_
