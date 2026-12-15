---
type: discovery
title: Skill Discovery: pa-setup
description: Inspection of the personal-assistant:pa-setup skill definition
resource: agentmemory://observation/obs_mxnq3pk6_0ac00e82b270
tags: ["skill-based architecture", "guided setup", "preference management", "stateful interview", "discovery"]
timestamp: 2026-12-14T20:26:32.358944+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

The agent inspected the documentation for the 'pa-setup' skill. This skill is used for interactive user profiling and preference management within the personal-assistant plugin, utilizing a specific set of JSON-based operations.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guided Personal Assistant setup, preference review, and "grill me" profile interviews.
- Operational constraints: One question per message; record answers immediately; never write core files (SOUL.md, USER.md) before explicit apply.
- Key operations: start, record, propose, pause, decline, status.
- Sibling skills include: agent-wallet-payments, airline-check-in, travel-action-orchestrator, etc.

## Concepts
- skill-based architecture
- guided setup
- preference management
- stateful interview

## Files
- `personal-assistant/pa-setup`

_Importance: 5 · Confidence: 1_
