---
type: discovery
title: Skill Discovery: pa-setup
description: Inspecting personal-assistant:pa-setup skill definition
resource: agentmemory://observation/obs_mxntzbwy_27feffbabd99
tags: ["guided setup", "profile interview", "skill discovery", "personal assistant", "pa-setup", "discovery"]
timestamp: 2026-12-14T22:15:06.514544+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'pa-setup' skill to understand its operational logic. This skill is used for guided user preference discovery and profile building through a structured interview process.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guides Personal Assistant setup and profile interview ("grill me").
- Operation pattern: Uses a single wrapper `pa(operation="setup", data={...})` for all actions.
- Supported actions: start, record, propose, status, pause, decline, apply, fresh-check.
- Constraints: One question per message; never write SOUL.md/USER.md before explicit apply; never perform autonomous financial/social actions without confirmation.

## Concepts
- guided setup
- profile interview
- skill discovery
- personal assistant
- pa-setup

## Files
- `personal-assistant/pa-setup`

_Importance: 5 · Confidence: 1_
