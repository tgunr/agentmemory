---
type: Error
title: Ambiguous skill name model-selection-routing
description: skill_view lookup failed due to duplicate skill matches across local and external dirs
resource: agentmemory://observation/obs_munxtnyw_e72eb586952c
tags: ["skill lookup", "ambiguous skill name", "categorized path", "skill directory collision", "error"]
timestamp: 2026-09-30T10:03:33.654564+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

The skill_view tool was invoked with the bare name "model-selection-routing" but found two matching SKILL.md files in different directories (local ~/.hermes and external /Volumes/alpha). The system rejected the ambiguous lookup and demands a categorized path or unique skill name to proceed.

## Facts
- Skill name "model-selection-routing" matched 2 skills, causing ambiguous match error
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- System refused to guess and requires explicit categorized path to disambiguate
- Hint: pass full relative path (category/skill-name) or rename one colliding skill

## Concepts
- skill lookup
- ambiguous skill name
- categorized path
- skill directory collision

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
