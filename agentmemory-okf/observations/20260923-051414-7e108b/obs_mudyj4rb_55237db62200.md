---
type: Error
title: Ambiguous skill name resolution
description: Failed to load skill 'model-selection-routing' due to duplicate names
resource: agentmemory://observation/obs_mudyj4rb_55237db62200
tags: ["skill resolution", "namespace collision", "ambiguous resource path", "error"]
timestamp: 2026-09-23T10:25:40.050679+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The skill_view tool failed because the requested skill name exists in both the local .hermes directory and an external sources directory. The system refuses to guess which version to load to prevent ambiguity.

## Facts
- Skill name 'autonomous-ai-agents/model-selection-routing' is ambiguous.
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Resolution requires providing the full relative path or renaming one of the skills.

## Concepts
- skill resolution
- namespace collision
- ambiguous resource path

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
