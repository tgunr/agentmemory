---
type: Error
title: skill_manage patch refused for optimize skill
description: Autonomous curation blocked on user-owned skill
resource: agentmemory://observation/obs_mtfb1s4u_d788900cfd2b
tags: ["skill curation", "curator-managed skill", "user-owned skill protection", "error"]
timestamp: 2026-08-30T04:24:09.385821+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

An attempt to patch the 'optimize' skill via skill_manage was refused because the skill is user-owned rather than curator-managed. Autonomous curation cannot modify it without explicit opt-in via `hermes curator adopt optimize`.

## Facts
- skill_manage patch action attempted on skill 'optimize'
- Failed: skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt optimize` to opt it in
- Patch content included optimize docs: options, active-profile apply target, agentmemory permanent server rule, desktop slash-box pitfalls

## Concepts
- skill curation
- curator-managed skill
- user-owned skill protection

## Files
- `~/.hermes/skills/optimize`

_Importance: 4 · Confidence: 1_
