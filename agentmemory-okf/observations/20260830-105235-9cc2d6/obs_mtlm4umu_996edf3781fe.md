---
type: CommandRun
title: Skill registration pattern check in autonomous-ai-agents
description: Verified optimize skill metadata and absence of 'command:' field across skills
resource: agentmemory://observation/obs_mtlm4umu_996edf3781fe
tags: ["skill registration", "YAML frontmatter", "autonomous AI agents", "MCP classifier", "commandrun"]
timestamp: 2026-09-03T14:21:05.427393+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A terminal command inspected skill registration patterns. The optimize skill defines standard YAML frontmatter (name, description, version, author) but no skill in the directory declares a 'command:' field, indicating skills are not referenced by executable commands in their metadata.

## Facts
- Skill optimize is registered at ~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md
- Skill fields: name: optimize, version: 1.0.0, author: Hermes Agent
- Skill description: Combined prompt router + MCP classifier to suggest model and MCP servers in one pass
- No skills under ~/.hermes/skills/autonomous-ai-agents/*/SKILL.md use a 'command:' field

## Concepts
- skill registration
- YAML frontmatter
- autonomous AI agents
- MCP classifier

## Files
- `~/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 4 · Confidence: 1_
