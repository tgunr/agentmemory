---
type: Error
title: Ambiguous skill name: model-selection-routing
description: Skill exists in two locations; load by categorized path
resource: agentmemory://observation/obs_muny7dxo_7104dd12ecf3
tags: ["skill routing", "ambiguous skill name", "error"]
timestamp: 2026-09-30T10:14:13.834535+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 4
confidence: 1
---
# Summary

The skill lookup failed because "model-selection-routing" resolves to two SKILL.md files across the local skills dir and external_dirs. To load it, the caller must pass the categorized relative path "autonomous-ai-agents/model-selection-routing" or rename one skill.

## Facts
- skill_view called with name "model-selection-routing"
- Two matches found: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md and /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Hint: pass full relative path (e.g., 'category/skill-name') or rename one colliding skill

## Concepts
- skill routing
- ambiguous skill name

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 4 · Confidence: 1_
