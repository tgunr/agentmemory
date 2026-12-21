---
type: Search
title: Ambiguous skill name resolution failure
description: skill_view lookup for 'model-selection-routing' matched two paths
resource: agentmemory://observation/obs_mudzc7up_411bf49d6fa6
tags: ["skill lookup", "skill name collision", "categorized path", "skill directory", "hermes skills", "search"]
timestamp: 2026-09-23T10:48:17.088111+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

The skill_view tool was invoked with the bare name 'model-selection-routing', but the name collides between two skill directories (local Hermes skills and an external knowledge volume). The call returned an error refusing to guess, requiring the user to specify a full categorized path or disambiguate by renaming one skill.

## Facts
- Skill name 'model-selection-routing' is ambiguous across local skills dir and external_dirs
- Two matching paths: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md and /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- System refuses to guess and requires explicit categorized path
- Hint: use category/skill-name format or rename one colliding skill to make names unique

## Concepts
- skill lookup
- skill name collision
- categorized path
- skill directory
- hermes skills

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
