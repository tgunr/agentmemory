---
type: discovery
title: Skill discovery: personal-assistant:pa-setup
description: Inspecting the capabilities and rules of the PA setup skill
resource: agentmemory://observation/obs_mxokh4ys_78ae1ea932cf
tags: ["skill discovery", "profile interview", "preference management", "guided setup", "discovery"]
timestamp: 2026-12-15T10:36:47.332624+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'pa-setup' skill to understand its operational logic. This skill manages user preference gathering through a structured interview process and uses specific actions to record progress and propose changes to user profiles.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guides Personal Assistant setup/review via a "grill me" profile interview.
- Operational modes: start, record, propose, pause, decline, and status.
- Constraints: Ask one question per message; record every answer immediately; never write core files (SOUL.md, USER.md) before explicit apply.
- Sibling skills include: agent-wallet-payments, airline-check-in, travel-action-orchestrator, and many others.

## Concepts
- skill discovery
- profile interview
- preference management
- guided setup

## Files
- `personal-assistant:pa-setup`

_Importance: 5 · Confidence: 1_
