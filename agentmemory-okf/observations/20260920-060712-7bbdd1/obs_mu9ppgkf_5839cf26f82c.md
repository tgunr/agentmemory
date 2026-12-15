---
type: Error
title: Ambiguous skill name error
description: Failed to execute skill_view due to duplicate skill names
resource: agentmemory://observation/obs_mu9ppgkf_5839cf26f82c
tags: ["skill ambiguity", "namespace collision", "skill management", "error"]
timestamp: 2026-09-20T11:07:34.043618+00:00
source: agentmemory
session_id: 20260920_060712_7bbdd1
importance: 5
confidence: 1
---
# Summary

The tool call failed because two different skill files share the same identifier across local and external directories. The agent must specify the full path or resolve the naming collision to proceed.

## Facts
- Skill name 'autonomous-ai-agents/hermes-workspace-context' is ambiguous
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md

## Concepts
- skill ambiguity
- namespace collision
- skill management

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 5 · Confidence: 1_
