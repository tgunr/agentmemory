---
type: Error
title: Ambiguous skill name for model-selection-routing
description: skill_view failed because two skills share the same categorized name
resource: agentmemory://observation/obs_muuvorqs_28e3527acefc
tags: ["skill discovery", "ambiguous skill name", "skill path resolution", "Hermes skills", "error"]
timestamp: 2026-10-05T06:38:09.266097+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

The skill_view request for autonomous-ai-agents/model-selection-routing was rejected because both a local skills directory and an external directory contain a skill with the same name. The agent must load the skill using a full categorized path or resolve the duplicate before proceeding.

## Facts
- Requested skill: autonomous-ai-agents/model-selection-routing
- Tool returned success: false with error: Ambiguous skill name 'autonomous-ai-agents/model-selection-routing': 2 skills match across your local skills dir and external_dirs. Refusing to guess — load one explicitly by its categorized path.
- Matching skill paths: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md and /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Hint: pass the full relative path instead of the bare name, or rename one colliding skill so each name is unique.

## Concepts
- skill discovery
- ambiguous skill name
- skill path resolution
- Hermes skills

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 3 · Confidence: 1_
