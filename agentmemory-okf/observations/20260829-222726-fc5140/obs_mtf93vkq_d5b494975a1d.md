---
type: FileRead
title: Read optimize.py combined classifier script
description: /Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py
resource: agentmemory://observation/obs_mtf93vkq_d5b494975a1d
tags: ["model routing", "MCP server classification", "model guard", "classificare servidores MCP", "enrutamiento de modelos", "fileread"]
timestamp: 2026-08-30T03:29:47.917241+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 2
confidence: 1
---
# Summary

Read the optimize.py script which unifies model routing and MCP server classification. The script includes a model guard that validates suggested providers against config.yaml before emitting /model commands, fixing a prior bug where unconfigured providers like kilocode were suggested. It runs classify.py and router.py as subprocesses and produces a unified suggestion, with optional --apply to persist MCP flag changes.

## Facts
- optimize.py combines model-selection-routing (router.py) and classify (classify.py + fm_router) into one pass
- Script is suggest-only by default; --apply writes MCP server enabled flags via apply_classify.py and prints /model command
- Model guard checks config.yaml providers block before emitting /model command to avoid suggesting unconfigured providers like kilocode
- Previous bug caused /optimize to emit /model kilocode/... on machines where kilocode was not configured
- Router script path resolves to SKILL_DIR.parent.parent/model-selection-routing/scripts/router.py
- Uses HERMES_HOME env var or ~/.hermes/config.yaml to read configured providers
- Supports --list flag to show maps and exit, and --enable flag to override MCP server set

## Concepts
- model routing
- MCP server classification
- model guard
- classificare servidores MCP
- enrutamiento de modelos

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 2 · Confidence: 1_
