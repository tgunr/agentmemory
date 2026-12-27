---
type: Error
title: Ambiguous skill name collision in skill_view
description: skill_view failed because 'autonomous-ai-agents/model-selection-routing' matches two skills across different directories
resource: agentmemory://observation/obs_mujsyv97_fded4e35eeea
tags: ["skill name collision", "Hermes skill routing", "skill directory disambiguation", "error"]
timestamp: 2026-09-27T12:36:33.592425+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

The skill_view tool call failed because the bare skill name 'autonomous-ai-agents/model-selection-routing' resolved to two different SKILL.md files in separate skill directories. The system requires an explicitly categorized path to disambiguate, preventing silent selection of the wrong skill.

## Facts
- Tool skill_view was called with name 'autonomous-ai-agents/model-selection-routing'
- Error: Ambiguous skill name — 2 skills match across local skills dir and external_dirs, refusing to guess
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Hint: Pass full relative path (category/skill-name) or rename one colliding skill to make names unique

## Concepts
- skill name collision
- Hermes skill routing
- skill directory disambiguation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 3 · Confidence: 1_
