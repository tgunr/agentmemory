---
type: Error
title: Skill view ambiguous name error
description: model-selection-routing exists in two skill directories
resource: agentmemory://observation/obs_muuw8omt_50793fb54fcf
tags: ["skill resolution", "ambiguous skill name", "error"]
timestamp: 2026-10-05T06:53:38.351968+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 2
confidence: 1
---
# Summary

A skill_view call failed because the skill name is ambiguous across the local skills directory and an external directory. The caller must disambiguate by using a full categorized path or renaming one skill.

## Facts
- Skill name 'autonomous-ai-agents/model-selection-routing' matches two paths
- Local path: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- External path: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Hint: pass full relative path or rename colliding skill

## Concepts
- skill resolution
- ambiguous skill name

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 2 · Confidence: 1_
