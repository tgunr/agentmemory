---
type: Error
title: Ambiguous skill name collision on skill_view
description: skill_view failed because 'autonomous-ai-agents/model-selection-routing' matches two skills across local and external dirs
resource: agentmemory://observation/obs_mudzekdq_dec6658736a7
tags: ["skill name collision", "Hermes skills directory", "external_dirs skill routing", "error"]
timestamp: 2026-09-23T10:50:06.635837+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned an error because the bare skill name 'autonomous-ai-agents/model-selection-routing' resolved to two different SKILL.md files—one in the local Hermes skills directory and one in an external knowledge volume. The system refused to auto-select and requires an explicit categorized path or disambiguation by renaming.

## Facts
- Tool: skill_view with input name 'autonomous-ai-agents/model-selection-routing'
- Error: Ambiguous skill name — 2 skills match, refusing to guess
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Hint: Use full relative categorized path (category/skill-name) or rename one colliding skill

## Concepts
- skill name collision
- Hermes skills directory
- external_dirs skill routing

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
