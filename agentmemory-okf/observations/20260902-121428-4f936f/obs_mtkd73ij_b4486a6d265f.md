---
type: discovery
title: Loaded optimize skill: model and MCP suggestion in one pass
description: Skill v1.0.0 documents a combined prompt router and MCP classifier workflow.
resource: agentmemory://observation/obs_mtkd73ij_b4486a6d265f
tags: ["prompt routing", "MCP server classification", "Hermes Agent skill", "slash command workflow", "config.yaml path resolution", "permanent MCP server agentmemory", "discovery"]
timestamp: 2026-09-02T17:23:07.527587+00:00
source: agentmemory
session_id: 20260902_121428_4f936f
importance: 6
confidence: 1
---
# Summary

Loading the optimize skill revealed a workflow that routes a prompt to a model and classifies the minimal MCP server set, then applies both on user accept. The document contains important operational rules about where suggestions are persisted, which servers must stay enabled, and how the Hermes config path is resolved. These details matter because misconfigured paths or disabling agentmemory can silently break applies.

## Facts
- The optimize skill (version 1.0.0, author Hermes Agent, MIT license) suggests both the right model and the right MCP servers in one pass and applies both on accept.
- Model routing uses model-selection-routing/scripts/router.py to pick the cheapest viable provider and model, while MCP classification uses classify/scripts/classify.py to select the minimal server set via the on-device FM router.
- The combined entry point is python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py with the prompt argument; it prints MODEL and PROVIDER plus MCP SERVERS sections and the apply actions.
- The script saves the prompt and suggestion to get_hermes_home()/.optimize_last.json in the same directory as the config.yaml the apply writes, not in profiles/<active>/.
- Interactive apply lets the script write its own flags; from the chat slash box the saved suggestion is re-applied with python3 .../optimize.py --apply-last, where --last only shows it and --apply classifies and applies in one go.
- Permanent rule: agentmemory is the only permanent server and an apply must never disable it; apply_classify.py enforces this with PERMANENT_SERVERS set containing agentmemory, which is force-written enabled true and excluded from the disable sweep.
- Config resolution mirrors Hermes core hermes_cli.config.get_config_path: both apply_classify.py and optimize.py use get_hermes_home()/config.yaml without appending profiles/name, because the gateway worker has HERMES_HOME already pointing at profiles/name; hardcoding profiles/default/config.yaml becomes a silent no-op when HERMES_HOME is root.
- Shared helper classify/scripts/_hermes_home.py provides an import-safe get_hermes_home() that uses hermes_constants when importable.
- The skill content was truncated after the Options section.

## Concepts
- prompt routing
- MCP server classification
- Hermes Agent skill
- slash command workflow
- config.yaml path resolution
- permanent MCP server agentmemory

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `model-selection-routing/scripts/router.py`
- `classify/scripts/classify.py`
- `apply_classify.py`
- `classify/scripts/_hermes_home.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
