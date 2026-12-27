---
type: file_edit
title: Expand multi-model switch documentation in SKILL.md
description: Patch to turboquant-mlx-serving/SKILL.md adds LaunchAgent pattern and /model visibility rules
resource: agentmemory://observation/obs_mt9zb4ql_5b7287db3f35
tags: ["LaunchAgent", "model switching", "MLX serving", "/model endpoint visibility", "turboquant", "file_edit"]
timestamp: 2026-08-26T10:56:39.355691+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A patch expanded the documentation for the TurboQuant MLX serving setup in SKILL.md. It replaced a brief note about extending tq_switch.sh with a detailed generic LaunchAgent pattern using a current-model marker file so a single /tq-stop unloads whichever 8B/14B/27B model is resident on :8000. It also added section 5b explaining that /model only shows models statically listed under the active provider's models dict, not models merely returned by /v1/models.

## Facts
- Section 5 rewritten to describe a generic, size-agnostic LaunchAgent pattern for switching 8B/14B/27B models on port 8000
- The plist invokes turboquant-serve.sh wrapper reading marker file ~/.hermes/turboquant-current-model; tq_switch.sh writes the marker and launchctl loads the plist; tq-stop unloads it
- Scripts tq_switch.sh and turboquant-serve.sh live at /Users/davec/MCP_Local/turboquant-mlx-work/ and are reusable templates
- New section 5b: /model picker enumerates from active provider's models: dict, not a live /v1/models probe for custom OpenAI-compatible providers
- To appear in /model, model paths must be merged into turboquant provider's models dict in profiles develop + ollama, with bare tq08/tq14/tq27 keys

## Concepts
- LaunchAgent
- model switching
- MLX serving
- /model endpoint visibility
- turboquant

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
