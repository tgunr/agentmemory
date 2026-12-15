---
type: discovery
title: Skill Discovery: personal-assistant:pa-setup
description: Inspecting the Personal Assistant setup and profile interview skill
resource: agentmemory://observation/obs_mxnnzq9o_d1e7cdfee148
tags: ["guided setup", "profile interview", "preference gathering", "personal-assistant:pa-setup", "discovery"]
timestamp: 2026-12-14T19:27:27.420556+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'pa-setup' skill within the 'personal-assistant' plugin. This skill is responsible for the guided user onboarding and preference gathering process, including a structured interview mode.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guides setup or review of Personal Assistant via "grill me" profile interviews.
- Key workflow: One-question turns, discovery-grounded recommendations, and recording answers.
- Commands: Supports "/pa setup grill" to start/resume interviews.
- Operations use a unified wrapper: pa(operation="setup", data={"action": "..."})
- Allowed actions: start, record, propose, pause, decline, status.

## Concepts
- guided setup
- profile interview
- preference gathering
- personal-assistant:pa-setup

## Files
- `personal-assistant/pa-setup`

_Importance: 5 · Confidence: 1_
