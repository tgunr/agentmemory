---
type: FileRead
title: Viewed personal-assistant:pa-setup skill definition
description: Retrieved full skill guide for PA setup/review flow via skill_view
resource: agentmemory://observation/obs_mxyt23g5_bbab49db8cb8
tags: ["personal-assistant setup", "profile interview", "preference writes", "pa setup operations", "fileread"]
timestamp: 2026-12-22T14:34:43.829466+00:00
source: agentmemory
session_id: local-a56d01235ad89dbf1e345f874a23cb5dcd3fb9130d51ca42d1dc8b600f5a62f5
importance: 4
confidence: 1
---
# Summary

The skill_view tool successfully loaded the pa-setup skill definition. The skill governs a guided, one-question-at-a-time Personal Assistant setup/review interview with strict rules around recording answers, deferring writes until explicit apply, and supporting pause/decline. All setup operations are funneled through the pa(operation="setup") wrapper.

## Facts
- skill_view returned success for "personal-assistant:pa-setup" (duration 144ms)
- Skill is part of the personal-assistant plugin; siblings include daily-ops, follow-through, trip-concierge, and others
- Purpose: guide PA setup/review including "grill me" profile interview, discovery, one-question turns, approved preference writes, fresh-session check
- Rules: one question per message with recommended answer; "skip"/"later"/"you decide" always work; record every section answer immediately including skipped IDs; never write SOUL.md, USER.md, manual, context files, or automation preferences before explicit apply; pause/decline actions available; never pay, book, send, contact, or cancel without confirmation
- Setup operations use pa(operation="setup", data={...}) wrapper with actions: start, record, propose, status, pause, decline
- Progress lives in the pa:setup record, not a state-loop event

## Concepts
- personal-assistant setup
- profile interview
- preference writes
- pa setup operations

## Files
- `personal-assistant:pa-setup`

_Importance: 4 · Confidence: 1_
