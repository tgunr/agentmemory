---
type: CommandRun
title: Inspected Kanban config defaults for auto-decomposition
description: Checked hermes_cli/config_defaults.py kanban section in the Hermes agent repo
resource: agentmemory://observation/obs_mupvwus1_82a0f620399b
tags: ["Kanban decomposition", "Triage tasks", "auto_decompose", "auto_decompose_per_tick", "orchestrator_profile", "auxiliary.kanban_decomposer", "Hermes agent config defaults", "commandrun"]
timestamp: 2026-10-01T18:45:35.567481+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

Ran a Python inspection of the kanban defaults in hermes_cli/config_defaults.py and extracted the relevant auto-decomposition keys. The config enables automatic Triage task decomposition up to 3 tasks per tick, with empty orchestrator and default-assignee settings. These defaults affect orchestration behavior and auxiliary LLM load.

## Facts
- The command read ~/.hermes/hermes-agent/hermes_cli/config_defaults.py and extracted the kanban config block.
- orchestrator_profile is set to an empty string, meaning the default profile for root/orchestration tasks after Triage decomposition.
- default_assignee is set to an empty string.
- auto_decompose is True, which auto-runs the decomposer on Triage tasks every tick.
- auto_decompose_per_tick is 3, limiting triage tasks decomposed per tick and bounding the auxiliary LLM burst during a bulk load.
- Comments state auto_decompose False means manual decomposition via the hermes kanban decompose command or the dashboard's Decompose button.
- The comment notes orchestrator_profile does not control the decomposer LLM path, which is configured under auxiliary.kanban_decomposer.

## Concepts
- Kanban decomposition
- Triage tasks
- auto_decompose
- auto_decompose_per_tick
- orchestrator_profile
- auxiliary.kanban_decomposer
- Hermes agent config defaults

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 3 · Confidence: 1_
