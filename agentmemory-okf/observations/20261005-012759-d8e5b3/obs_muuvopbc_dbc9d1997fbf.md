---
type: Error
title: Ambiguous skill name blocks model-selection-routing load
description: Skill lookup for model-selection-routing failed because two skills share the same name.
resource: agentmemory://observation/obs_muuvopbc_dbc9d1997fbf
tags: ["skill_view", "skill discovery", "ambiguous skill names", "skill path resolution", "Hermes skills", "error"]
timestamp: 2026-10-05T06:38:06.117725+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The skill_view call for model-selection-routing was rejected because two skills share that name across local and external skill directories. The agent needs an explicit categorized path or a rename to disambiguate before loading.

## Facts
- skill_view for name "model-selection-routing" returned success=false with an ambiguous skill name error.
- Two matching skills were found across the local skills dir and external_dirs.
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- The system refused to guess and required loading by full relative path or renaming one colliding skill.

## Concepts
- skill_view
- skill discovery
- ambiguous skill names
- skill path resolution
- Hermes skills

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 3 · Confidence: 1_
