---
type: discovery
title: Skill discovery: personal-assistant:daily-ops
description: Inspecting the daily-ops skill capabilities and configuration
resource: agentmemory://observation/obs_mxorrpci_b611e0cf6d5d
tags: ["scheduled read-only briefs", "inbox triage", "calendar integration", "JSON briefing packets", "personal-assistant", "discovery"]
timestamp: 2026-12-15T14:00:57.618748+00:00
source: agentmemory
session_id: local-4c54a4e81f072474add58765c2ebc60bacbcbfd374b777aa6ceed95d16d83328
importance: 4
confidence: 1
---
# Summary

The agent inspected the 'daily-ops' skill within the 'personal-assistant' plugin to understand its functionality. This skill provides read-only scheduled briefs (morning/evening) and a watchdog mechanism to assist with inbox triage and meeting confirmations.

## Facts
- Skill name: personal-assistant:daily-ops
- Purpose: Provides morning/evening briefing JSON packets and a priority watchdog.
- Morning packet: Covers next 36 hours, unread messages, trip context, and travel-booking mail.
- Evening packet: Covers tomorrow's timeline, meetings_to_confirm, and unread mail.
- Integrations: Feeds personal-assistant:r6-inbox-replies and personal-assistant:r4-calendar-meeting.
- Setup requirements: Requires HERMES_HOME or DAILY_OPS_PROFILE_ROOT; config file via DAILY_OPS_CONFIG.
- Calendar provider: Uses 'gog' (Google) and requires calendar.read_scope.accepted set to true.

## Concepts
- scheduled read-only briefs
- inbox triage
- calendar integration
- JSON briefing packets
- personal-assistant

## Files
- `personal_assistant/daily_ops/config.example.json`

_Importance: 4 · Confidence: 1_
