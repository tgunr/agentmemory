---
type: Error
title: Ambiguous skill name 'model-selection-routing'
description: Skill lookup failed due to duplicate names in local and external directories
resource: agentmemory://observation/obs_mulcjk5a_c3297d23111e
tags: ["skill routing", "namespace collision", "ambiguous path resolution", "error"]
timestamp: 2026-09-28T14:32:17.852877+00:00
source: agentmemory
session_id: 20260928_093143_335012
importance: 5
confidence: 1
---
# Summary

Attempting to view the 'model-selection-routing' skill failed because the name exists in both the local .hermes directory and an external volume. To resolve this, the full relative path must be provided or one skill must be renamed.

## Facts
- The skill name 'model-selection-routing' matches two different files.
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- The system requires an explicit categorized path to resolve ambiguity.

## Concepts
- skill routing
- namespace collision
- ambiguous path resolution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
