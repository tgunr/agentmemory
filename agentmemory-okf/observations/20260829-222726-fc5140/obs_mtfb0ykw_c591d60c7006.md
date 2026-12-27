---
type: FileRead
title: Viewed optimize skill definition
description: Combined model routing and MCP classification skill
resource: agentmemory://observation/obs_mtfb0ykw_c591d60c7006
tags: ["model routing", "MCP classification", "prompt optimization", "skill orchestration", "fileread"]
timestamp: 2026-08-30T04:23:31.082946+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The optimize skill documentation describes a unified workflow that selects both a provider/model and a minimal MCP server set. It runs a combined script, asks for accept/modify/decline, and only applies changes after confirmation.

## Facts
- Skill name is optimize, version 1.0.0, author Hermes Agent, license MIT.
- Description: combined prompt router plus MCP classifier that suggests model and MCP servers in one pass.
- Triggered by /optimize or optimization requests for both model and MCP surface.
- Runs model-selection-routing/scripts/router.py and classify/scripts/classify.py through classify/scripts/optimize.py.
- Default invocation is dry-run; --apply writes MCP enabled flags and prints the /model command.
- --enable server1 server2 overrides the classifier-selected MCP set.
- Accept applies MCP toggles in config.yaml and emits /model provider/model for the agent to issue.
- Related commands are /classify and /route.

## Concepts
- model routing
- MCP classification
- prompt optimization
- skill orchestration

## Files
- `autonomous-ai-agents/optimize/SKILL.md`

_Importance: 4 · Confidence: 1_
