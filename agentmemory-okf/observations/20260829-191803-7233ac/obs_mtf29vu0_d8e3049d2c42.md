---
type: CommandRun
title: Inspected Hermes quick_commands and MCP router configs
description: Grep across ~/.hermes/config.yaml and profile configs for routing, classification, optimization, and ollama-router entries
resource: agentmemory://observation/obs_mtf29vu0_d8e3049d2c42
tags: ["Hermes config.yaml", "quick_commands", "model-selection-routing router.py", "classify.py and optimize.py", "MCP ollama-router", "mcp-ollama-router", "OpenRouter provider", "commandrun"]
timestamp: 2026-08-30T00:18:30.883472+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 2
confidence: 1
---
# Summary

A grep search found the Hermes quick_commands for routing, classification, and optimization defined in the main config and in the ai, cc, and default profiles. The entries point to local skill scripts and confirm an ollama-router MCP setup with a local PYTHONPATH. This is useful for understanding model-selection and MCP router integration without needing to read every config in full.

## Facts
- Main ~/.hermes/config.yaml defines quick_commands at lines 611-621: route invokes python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py; classify is at line 616 with its command near line 617, and optimize is at line 620 with its command near line 621, pointing to classify/optimize scripts under ~/.hermes/skills/autonomous-ai-agents/classify/scripts/.
- The ~/.hermes/profiles/ai/config.yaml has quick_commands at lines 171-183; route uses router.py, while classify and optimize pass "$1" to classify.py and optimize.py respectively.
- The ~/.hermes/profiles/cc/config.yaml has quick_commands at lines 573-592 with route, classify, and optimize commands mirroring the skill scripts; it also has openrouter config at line 235 and ollama-router at line 936.
- The ~/.hermes/profiles/default/config.yaml has quick_commands at lines 3-15 with route, classify "$1", and optimize "$1"; it also has ollama-router at line 245.
- Profile configs include an ollama-router MCP entry with ollama_router.server and PYTHONPATH /Users/davec/MCP_Local/mcp-ollama-router/src; main and profile configs also reference openrouter-provider or OpenRouter provider configuration.

## Concepts
- Hermes config.yaml
- quick_commands
- model-selection-routing router.py
- classify.py and optimize.py
- MCP ollama-router
- mcp-ollama-router
- OpenRouter provider

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
