---
type: FileRead
title: Viewed optimize skill definition
description: skill_view(name="optimize") returned SKILL.md content and metadata
resource: agentmemory://observation/obs_mtf9dbbk_d2ab23ea0058
tags: ["model routing", "MCP classification", "skill definition (SKILL.md)", "prompt optimization", "/optimize command", "fileread"]
timestamp: 2026-08-30T03:37:08.235532+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

The agent retrieved the full definition of the "optimize" skill, which describes a combined prompt router and MCP classifier that suggests both the optimal model/provider and minimal MCP server set for a prompt in a single pass. The skill is gated behind user accept/decline/modify and only writes live config (MCP flags) or emits /model commands after confirmation. This matters because it reveals the unified optimization workflow and its underlying scripts for future task planning.

## Facts
- Skill name: optimize; version 1.0.0; author: Hermes Agent; license: MIT
- Path: autonomous-ai-agents/optimize/SKILL.md; skill dir: /Users/davec/.hermes/skills/autonomous-ai-agents/optimize
- Combines model routing (model-selection-routing/scripts/router.py) and MCP classification (classify/scripts/classify.py) in one pass
- Entry point: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py; dry-run by default, --apply writes MCP enabled flags and prints /model command
- User accept gate required before applying; options include --enable server1 server2 … to override classifier
- Linked scripts: classify.py, apply_classify.py, router.py; related commands /classify, /route, /optimize; reference references/dispatch.md

## Concepts
- model routing
- MCP classification
- skill definition (SKILL.md)
- prompt optimization
- /optimize command

## Files
- `autonomous-ai-agents/optimize/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize`

_Importance: 3 · Confidence: 1_
