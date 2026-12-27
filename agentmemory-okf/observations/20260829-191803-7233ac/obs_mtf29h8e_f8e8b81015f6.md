---
type: discovery
title: Viewed the "optimize" skill definition
description: skill_view(name="optimize") returned SKILL.md content
resource: agentmemory://observation/obs_mtf29h8e_f8e8b81015f6
tags: ["model routing", "MCP classification", "prompt router", "skill definition", "discovery"]
timestamp: 2026-08-30T00:18:11.964305+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The agent viewed the "optimize" skill via skill_view. The skill combines model routing and MCP classification into a single suggestion, gated behind user acceptance, with an --apply mode that writes live MCP enabled flags and emits a /model command.

## Facts
- Skill name: optimize, version 1.0.0, author: Hermes Agent, license: MIT
- Description: Combined prompt router + MCP classifier that suggests the right model and right MCP servers in one pass, applying both on accept
- Skill path: autonomous-ai-agents/optimize/SKILL.md; skill directory: /Users/davec/.hermes/skills/autonomous-ai-agents/optimize
- Runs model-selection-routing/scripts/router.py for model routing and classify/scripts/classify.py for MCP classification
- Combined script: ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py with --apply flag to write MCP flags and print /model command
- Accept gate required: yes applies, no does nothing, modify allows overriding servers/model before applying
- Related commands: /classify (MCP only), /route (model only), /optimize (both)
- Referenced file: references/dispatch.md about /optimize surfacing and redundant-skill-removal incident history

## Concepts
- model routing
- MCP classification
- prompt router
- skill definition

## Files
- `autonomous-ai-agents/optimize/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
