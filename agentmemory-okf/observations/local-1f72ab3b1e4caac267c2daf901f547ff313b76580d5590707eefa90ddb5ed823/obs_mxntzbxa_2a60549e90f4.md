---
type: discovery
title: Skill Discovery: personal-assistant:daily-ops
description: Inspecting the daily-ops skill capabilities and configuration
resource: agentmemory://observation/obs_mxntzbxa_2a60549e90f4
tags: ["scheduled briefs", "read-only automation", "inbox triage", "personal-assistant plugin", "daily-ops", "discovery"]
timestamp: 2026-12-14T22:15:06.526623+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'daily-ops' skill within the 'personal-assistant' plugin. This skill manages read-only daily briefings and priority monitoring, integrating with other PA skills for inbox and calendar management.

## Facts
- Skill name: personal-assistant:daily-ops
- Purpose: Provides scheduled morning/evening briefs, priority watchdog, and inbox triage.
- Morning Brief: JSON packet covering 36 hours of context, unread messages, and travel info.
- Evening Brief: JSON packet for tomorrow's timeline and meeting confirmations.
- Integrations: Feeds into r6-inbox-replies and r4-calendar-meeting.
- Configuration: Requires HERMES_HOME or DAILY_OPS_PROFILE_ROOT and a daily_ops.config.json file.
- Calendar: Uses 'gog' provider; requires calendar_ids and read_scope.accepted.

## Concepts
- scheduled briefs
- read-only automation
- inbox triage
- personal-assistant plugin
- daily-ops

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 5 · Confidence: 1_
