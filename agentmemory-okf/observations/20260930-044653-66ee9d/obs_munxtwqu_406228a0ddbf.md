---
type: Error
title: Ambiguous skill name resolution failure
description: skill_view failed because the bare name matches two skills across local and external directories
resource: agentmemory://observation/obs_munxtwqu_406228a0ddbf
tags: ["skill resolution", "ambiguous skill name", "categorized path", "skill directory conflict", "error"]
timestamp: 2026-09-30T10:03:45.028101+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

The skill_view tool was invoked with a bare skill name that exists in both the local skills directory (~/.hermes/skills) and an external directory (/Volumes/alpha/sources/hermes-knowledge/skills). The system correctly refused to disambiguate and returned an error requiring an explicit full relative path or deduplication of the colliding skill names.

## Facts
- Tool: skill_view with input name "autonomous-ai-agents/model-selection-routing"
- Result: success=false, refusing to guess due to 2 matching skills
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Hint: pass full relative categorized path or rename one colliding skill to make names unique

## Concepts
- skill resolution
- ambiguous skill name
- categorized path
- skill directory conflict

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 3 · Confidence: 1_
