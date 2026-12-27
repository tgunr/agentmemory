---
type: Error
title: Ambiguous skill name model-selection-routing
description: skill_view failed: two matching skills in local and external directories
resource: agentmemory://observation/obs_mudyfi1j_6e7dc659020e
tags: ["skill name collision", "autonomous-ai-agents", "categorized skill path", "error"]
timestamp: 2026-09-23T10:22:50.645965+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The skill_view tool rejected the bare skill name "model-selection-routing" because it resolved to two identical SKILL.md files in separate skill directories: one under ~/.hermes/skills and another under an external volume. The engine refuses to guess and demands disambiguation via a categorized relative path or by renaming one of the colliding skills.

## Facts
- skill_view called with bare name "model-selection-routing"
- Error: Ambiguous skill name; 2 skills match across local skills dir and external_dirs
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- System requires full relative path (category/skill-name) or renaming one colliding skill

## Concepts
- skill name collision
- autonomous-ai-agents
- categorized skill path

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
