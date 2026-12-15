---
type: discovery
title: Search for model task and override patterns
description: Locating files related to task models, model overrides, and pinned models
resource: agentmemory://observation/obs_mupvxtno_9000fb69e01d
tags: ["model override", "task model", "pinned model", "model switching", "discovery"]
timestamp: 2026-10-01T18:46:20.769912+00:00
source: agentmemory
session_id: 20261001_120542_df63e6
importance: 4
confidence: 1
---
# Summary

The agent searched the codebase for model-related configuration and task handling logic. This helps identify how models are selected, overridden, or pinned during agent execution and CLI interactions.

## Facts
- Found 40 files matching patterns: task.model, model_override, or pinned_model
- Key files identified in providers, tui_gateway, agent, and gateway directories
- Includes model switching logic in cli_model_switch_mixin.py and slash_commands_model.py

## Concepts
- model override
- task model
- pinned model
- model switching

## Files
- `/Users/davec/.hermes/hermes-agent/providers/base.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/model_switch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_model_switch_mixin.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_model.py`
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`

_Importance: 4 · Confidence: 1_
