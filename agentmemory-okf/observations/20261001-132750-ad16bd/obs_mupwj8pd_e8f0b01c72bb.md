---
type: Error
title: Ambiguous skill name error for hermes-workspace-context
description: skill_view failed because the name matches two skill directories
resource: agentmemory://observation/obs_mupwj8pd_e8f0b01c72bb
tags: ["skill resolution", "ambiguous skill name", "skill directory collision", "error"]
timestamp: 2026-10-01T19:03:00.046735+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned an error because the requested skill name matches two different skill directories—one in the local Hermes skills dir and one in an external dir. The system refuses to guess which to load and instructs the caller to specify the full relative categorized path or rename one of the colliding skills so each name is unique.

## Facts
- Skill name 'autonomous-ai-agents/hermes-workspace-context' is ambiguous
- 2 skills match across local skills dir and external_dirs
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- System refuses to guess; requires full categorized path or renaming one colliding skill

## Concepts
- skill resolution
- ambiguous skill name
- skill directory collision

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 4 · Confidence: 1_
