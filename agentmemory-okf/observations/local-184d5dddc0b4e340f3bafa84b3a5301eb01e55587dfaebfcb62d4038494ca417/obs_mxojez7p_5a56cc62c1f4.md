---
type: discovery
title: Discover personal-assistant:pa-setup skill
description: Skill documentation and operational rules for PA setup
resource: agentmemory://observation/obs_mxojez7p_5a56cc62c1f4
tags: ["skill discovery", "guided setup interview", "profile preference management", "one-question turns", "discovery"]
timestamp: 2026-12-15T10:07:06.949524+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'pa-setup' skill documentation to understand how to guide a user through the Personal Assistant setup process. This includes learning the specific JSON command structures for recording answers and proposing changes to user profiles.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guided Personal Assistant setup/review via "grill me" profile interview.
- Key operations: start, record, propose, pause, decline, status.
- Operational rule: Ask one question per message with recommended answers.
- Constraint: Never write SOUL.md, USER.md, or automation preferences before explicit apply.
- Constraint: Never perform high-stakes actions (pay, book, contact) without confirmation.

## Concepts
- skill discovery
- guided setup interview
- profile preference management
- one-question turns

## Files
- `personal-assistant:pa-setup`

_Importance: 5 · Confidence: 1_
