---
type: discovery
title: Skill Discovery: pa-setup
description: Inspecting the personal-assistant:pa-setup skill definition
resource: agentmemory://observation/obs_mxnoic3o_fc96385b1fff
tags: ["skill-based architecture", "guided setup interview", "preference recording", "personal-assistant", "discovery"]
timestamp: 2026-12-14T19:41:55.524420+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 5
confidence: 1
---
# Summary

The agent inspected the metadata and operational logic for the 'pa-setup' skill. This skill is used to conduct guided user preference interviews and propose updates to the user's profile.

## Facts
- Skill name: personal-assistant:pa-setup
- Purpose: Guides Personal Assistant setup/review, including a "grill me" profile interview.
- Key operations: start, record, propose, applied, status, pause, decline.
- Rules: Ask one question per message; record answers immediately; never write core files (SOUL.md, USER.md) before explicit apply.
- Sibling skills include agent-wallet-payments, airline-check-in, and travel-action-orchestrator.

## Concepts
- skill-based architecture
- guided setup interview
- preference recording
- personal-assistant

## Files
- `personal-assistant:pa-setup`

_Importance: 5 · Confidence: 1_
