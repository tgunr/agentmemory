---
type: discovery
title: Optimize skill combines model routing + MCP classification in one pass
description: skill_view(name="optimize") returned full SKILL.md for the /optimize capability
resource: agentmemory://observation/obs_mtfa2b8h_b9bc9f87db37
tags: ["model routing", "MCP classification", "prompt optimization", "skill system", "/optimize slash command", "discovery"]
timestamp: 2026-08-30T03:56:34.526242+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The optimize skill was inspected, revealing it unifies model provider selection and MCP server classification into a single suggestion. It presents MODEL/PROVIDER and MCP SERVERS sections, waits for user accept/decline/modify, then applies MCP flag toggles and emits a /model command only after confirmation. This matters because it is a stateful, gated optimization tool that touches live config and model routing, and is linked to a prior redundant-skill-removal incident.

## Facts
- Skill name: optimize, version 1.0.0, author Hermes Agent, license MIT
- Path: autonomous-ai-agents/optimize/SKILL.md; skill dir: /Users/davec/.hermes/skills/autonomous-ai-agents/optimize
- Runs model-selection-routing/scripts/router.py (model routing) and classify/scripts/classify.py (MCP classification) together
- CLI: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "<prompt>" [--apply | --enable server1 ...]
- Dry-run by default; --apply writes MCP enabled flags in config.yaml and prints /model <provider/model> command
- Accept gate: yes/no/modify before applying; stateful
- Related commands: /classify (MCP only), /route (model only), /optimize (both)
- References references/dispatch.md which covers the redundant-skill-removal incident history

## Concepts
- model routing
- MCP classification
- prompt optimization
- skill system
- /optimize slash command

## Files
- `autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
