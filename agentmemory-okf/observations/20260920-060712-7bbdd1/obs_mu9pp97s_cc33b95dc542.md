---
type: Error
title: Skill Name Collision for hermes-workspace-context
description: Attempted to access skill via skill_view tool
resource: agentmemory://observation/obs_mu9pp97s_cc33b95dc542
tags: ["skill ambiguity", "path resolution", "hermes-workspace-context", "error"]
timestamp: 2026-09-20T11:07:24.518580+00:00
source: agentmemory
session_id: 20260920_060712_7bbdd1
importance: 5
confidence: 1
---
# Summary

The skill_view tool failed because the requested skill name is ambiguous due to duplicates in local and external directories. To resolve this, the full relative path or a unique name must be provided.

## Facts
- Skill 'hermes-workspace-context' exists in two separate directories
- Match 1: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- Match 2: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md
- Tool requires explicit categorized path to resolve ambiguity

## Concepts
- skill ambiguity
- path resolution
- hermes-workspace-context

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/hermes-workspace-context/SKILL.md`

_Importance: 5 · Confidence: 1_
