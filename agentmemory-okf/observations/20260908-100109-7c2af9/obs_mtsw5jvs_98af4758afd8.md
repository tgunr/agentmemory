---
type: Error
title: Ambiguous skill name error
description: Attempted to view skill 'agentmemory-hermes-integration'
resource: agentmemory://observation/obs_mtsw5jvs_98af4758afd8
tags: ["skill ambiguity", "namespace collision", "Hermes skills", "error"]
timestamp: 2026-09-08T16:35:57.539919+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 4
confidence: 1
---
# Summary

The tool call to skill_view failed because two different skill definitions share the same name. I must use the categorized path to specify which version of the 'agentmemory-hermes-integration' skill I intend to use.

## Facts
- The skill name 'agentmemory-hermes-integration' is ambiguous due to duplicate names in different directories.
- Match 1: /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md
- Match 2: /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md
- Resolution requires providing the full relative path or renaming the skill.

## Concepts
- skill ambiguity
- namespace collision
- Hermes skills

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 4 · Confidence: 1_
