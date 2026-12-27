---
type: Error
title: Patch refused for user-owned skill 'optimize'
description: Background curator attempted to patch a non-curator-managed skill
resource: agentmemory://observation/obs_mtln7qa9_ba648f970baa
tags: ["skill curator", "user-owned skill protection", "error"]
timestamp: 2026-09-03T14:51:19.371836+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A background curator attempted to patch the 'optimize' skill but was refused because the skill is user-owned (created_by=None), not curator-managed. Autonomous curation cannot modify user-owned skills; the user must explicitly opt in via `hermes curator adopt optimize`.

## Facts
- skill_manage patch action failed for skill 'optimize'
- Error: skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Remediation: run `hermes curator adopt optimize` to opt it in

## Concepts
- skill curator
- user-owned skill protection

_Importance: 4 · Confidence: 1_
