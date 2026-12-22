---
type: discovery
title: Viewed personal-assistant:pa-setup skill definition
description: skill_view returned full pa-setup skill content
resource: agentmemory://observation/obs_mxvrtpgl_7619275f2b85
tags: ["personal-assistant setup", "pa-setup skill", "preference interview", "discovery"]
timestamp: 2026-12-20T11:36:54.303334+00:00
source: agentmemory
session_id: local-a9e2755aa6360854bddc1f2c93c3ed71b1ca0f50c9fea746786ff39ffa72cc20
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition for personal-assistant:pa-setup, revealing its setup interview workflow, operation contract, and file targets. This establishes how personal assistant preferences are discovered, proposed, and applied without directly writing memory files until explicit apply.

## Facts
- Skill name: personal-assistant:pa-setup, part of the personal-assistant plugin
- Purpose: Guides PA setup/review through discovery, one-question turns, approved preference writes, and fresh-session check
- Uses pa(operation=\"setup\") wrapper with actions: start, record, propose, applied, fresh_check, pause, decline
- File targets: user_memory, soul_section, manual_skill, context_file; pa_preferences is proposal-only
- Answer sources: user or discovered; skipped and asked IDs tracked in pa:setup record
- Sibling skills include agent-wallet-payments, travel-action-orchestrator, trip-concierge, and many others

## Concepts
- personal-assistant setup
- pa-setup skill
- preference interview

_Importance: 5 · Confidence: 1_
