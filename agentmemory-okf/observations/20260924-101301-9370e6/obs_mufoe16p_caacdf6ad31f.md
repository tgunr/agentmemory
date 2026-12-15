---
type: Error
title: Ambiguous skill name error
description: skill_view failed due to duplicate skill names
resource: agentmemory://observation/obs_mufoe16p_caacdf6ad31f
tags: ["skill routing", "namespace collision", "ambiguous identifier", "error"]
timestamp: 2026-09-24T15:17:18.334453+00:00
source: agentmemory
session_id: 20260924_101301_9370e6
importance: 4
confidence: 1
---
# Summary

An attempt to view the 'model-selection-routing' skill failed because the identifier is ambiguous. The system requires a specific categorized path to resolve the conflict between the local directory and the external volume.

## Facts
- Skill name 'model-selection-routing' exists in two different locations
- Local path: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- External path: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md

## Concepts
- skill routing
- namespace collision
- ambiguous identifier

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
