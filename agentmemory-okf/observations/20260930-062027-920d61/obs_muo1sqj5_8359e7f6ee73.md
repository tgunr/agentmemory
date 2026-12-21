---
type: Error
title: Ambiguous skill name error for model-selection-routing
description: skill_view tool failed due to duplicate skill names across directories
resource: agentmemory://observation/obs_muo1sqj5_8359e7f6ee73
tags: ["skill name collision", "categorized skill path", "Hermes skills directory", "error"]
timestamp: 2026-09-30T11:54:48.769929+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The skill_view tool was invoked with the bare name "model-selection-routing" but failed because an identically named skill exists in both the local Hermes skills directory and an external skills directory. The system requires disambiguation via a categorized relative path or renaming one of the colliding skills so each name is unique.

## Facts
- Skill name "model-selection-routing" matched 2 skills across local and external directories
- Local path: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- External path: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- System refuses to guess and requires explicit categorized path (category/skill-name)
- Hint suggests using full relative path or renaming one colliding skill for uniqueness

## Concepts
- skill name collision
- categorized skill path
- Hermes skills directory

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
