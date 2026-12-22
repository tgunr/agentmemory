---
type: Error
title: Curator patch refused for user-owned skill session-transfer
description: skill_manage patch rejected — skill not curator-managed (created_by=None)
resource: agentmemory://observation/obs_mtbzw9bo_a49d9e1a9a80
tags: ["skill curation", "curator-managed skills", "Hermes skill management", "user-owned skills", "error"]
timestamp: 2026-08-27T20:48:37.401431+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

The autonomous curator attempted to patch the session-transfer skill's SKILL.md to add a Quick Reference section documenting slash command syntax, but skill_manage refused because the skill is user-owned and not curator-managed. The system requires explicit adoption via `hermes curator adopt session-transfer` before autonomous patches can proceed.

## Facts
- Skill name: session-transfer
- Skill path: /Users/davec/.hermes/skills/rare/session-transfer/SKILL.md
- Attempted action: patch/replace to add Quick Reference slash command syntax section
- Error: Refusing background curator patch — skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested fix: run `hermes curator adopt session-transfer` to opt the skill in

## Concepts
- skill curation
- curator-managed skills
- Hermes skill management
- user-owned skills

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/SKILL.md`

_Importance: 4 · Confidence: 1_
