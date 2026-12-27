---
type: Error
title: Skill patch failed: autonomous-ai-agents/classify not found
description: skill_manage patch on non-existent skill in default profile
resource: agentmemory://observation/obs_mtf3m3a1_4f407abc933e
tags: ["skill management", "MCP reload", "profile not found", "documentation patch", "error"]
timestamp: 2026-08-30T00:56:00.022574+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The agent attempted to patch the skill 'autonomous-ai-agents/classify' to correct false documentation stating that `hermes mcp reload` exists. The operation failed because the skill is not present in the active 'default' profile. The intended correction advises users to use the `/reload-mcp now` chat command or toggle MCP off/on in settings instead of the non-existent CLI command.

## Facts
- Tool: skill_manage with action "patch"
- Target skill: autonomous-ai-agents/classify
- Active profile: default
- Error: Skill not found in active profile 'default'
- Patch attempted to replace incorrect `hermes mcp reload` documentation
- Correct guidance: use `/reload-mcp now` chat command or toggle MCP in Hermes Desktop settings

## Concepts
- skill management
- MCP reload
- profile not found
- documentation patch

## Files
- `autonomous-ai-agents/classify`

_Importance: 4 · Confidence: 1_
