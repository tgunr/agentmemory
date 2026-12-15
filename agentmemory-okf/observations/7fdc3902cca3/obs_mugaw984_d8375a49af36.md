---
type: discovery
title: Ambiguous Skill Path Conflict
description: Investigation of skill_view failures in previous session
resource: agentmemory://observation/obs_mugaw984_d8375a49af36
tags: ["skill ambiguity", "tool-call loop", "path resolution", "discovery"]
timestamp: 2026-09-25T01:47:20.113746+00:00
source: agentmemory
session_id: 7fdc3902cca3
importance: 5
confidence: 1
---
# Summary

A previous session attempted to view the 'model-selection-routing' skill but encountered errors due to path ambiguity between local and external directories. The agent entered a tool-call loop because it could not resolve the conflict using relative paths or absolute paths.

## Facts
- The skill 'model-selection-routing' exists in two locations: local and external.
- Local path: /Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- External path: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md
- The tool skill_view fails when names are ambiguous and refuses absolute paths.

## Concepts
- skill ambiguity
- tool-call loop
- path resolution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 5 · Confidence: 1_
