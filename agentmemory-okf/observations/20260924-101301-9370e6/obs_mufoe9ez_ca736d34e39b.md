---
type: Error
title: Skill lookup collision
description: Ambiguous skill name provided to skill_view
resource: agentmemory://observation/obs_mufoe9ez_ca736d34e39b
tags: ["skill disambiguation", "namespace collision", "error"]
timestamp: 2026-09-24T15:17:28.999380+00:00
source: agentmemory
session_id: 20260924_101301_9370e6
importance: 4
confidence: 1
---
# Summary

The tool call to view the 'model-selection-routing' skill failed because the skill name is not unique across local and external directories. The agent must specify the full relative path to resolve the ambiguity.

## Facts
- Skill name 'autonomous-ai-agents/model-selection-routing' matches two different locations
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md

## Concepts
- skill disambiguation
- namespace collision

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
