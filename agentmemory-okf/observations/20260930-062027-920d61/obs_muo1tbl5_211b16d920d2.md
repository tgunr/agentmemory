---
type: Error
title: Ambiguous skill name collision on model-selection-routing
description: skill_view failed because the same skill name exists in local and external skill directories
resource: agentmemory://observation/obs_muo1tbl5_211b16d920d2
tags: ["skill name collision", "skill_view", "Hermes skills directory", "error"]
timestamp: 2026-09-30T11:55:16.024884+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

The skill_view tool was invoked with the bare skill name "autonomous-ai-agents/model-selection-routing", but the call failed because that exact skill name exists in both the local skills directory and an external skills directory. Rather than arbitrarily selecting one, the system returned both matching SKILL.md paths and instructed the caller to disambiguate by using a full categorized relative path or by renaming one of the colliding skills.

## Facts
- Requested skill name: autonomous-ai-agents/model-selection-routing
- Error: Ambiguous skill name — 2 skills match across local skills dir and external_dirs
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- System refused to guess; hint advises passing full relative path (category/skill-name) or renaming one colliding skill

## Concepts
- skill name collision
- skill_view
- Hermes skills directory

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
