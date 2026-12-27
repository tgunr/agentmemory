---
type: Observation
title: Skill view: autonomous-ai-agents/optimize
description: Combined prompt router + MCP classifier skill definition
resource: agentmemory://observation/obs_mtf3ku6a_83eaa412fc60
tags: ["model routing", "MCP classification", "skill definition", "accept gate", "observation"]
timestamp: 2026-08-30T00:55:01.565440+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

The agent viewed the SKILL.md for the optimize skill, which combines model routing and MCP classification into a single pass. It runs router.py and classify.py to suggest the cheapest viable model and minimal MCP server set, prints a unified suggestion, and requires user acceptance before applying MCP flag changes and emitting the /model command.

## Facts
- Skill name: optimize (full: autonomous-ai-agents/optimize), version 1.0.0, author Hermes Agent, license MIT
- Skill path: autonomous-ai-agents/optimize/SKILL.md; directory /Users/davec/.hermes/skills/autonomous-ai-agents/optimize
- Combined engine script: classify/scripts/optimize.py; runs model-selection-routing/scripts/router.py and classify/scripts/classify.py
- --apply writes MCP enabled flags in config.yaml via classify/scripts/apply_classify.py and prints /model command
- Accept gate required: yes/no/modify before any state changes; default is dry-run
- Related commands: /optimize (both), /classify (MCP only), /route (model only); reference references/dispatch.md

## Concepts
- model routing
- MCP classification
- skill definition
- accept gate

## Files
- `autonomous-ai-agents/optimize/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize`

_Importance: 4 · Confidence: 1_
