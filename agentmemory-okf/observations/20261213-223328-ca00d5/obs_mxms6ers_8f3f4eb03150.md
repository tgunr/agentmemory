---
type: Observation
title: Model-switch skill documentation retrieved
description: skill_view for the model-switch skill (v2.0.0) explaining model tier switching via the prompt-time router
resource: agentmemory://observation/obs_mxms6ers_8f3f4eb03150
tags: ["model switching", "prompt-time router", "Hermes config", "model tiers", "skill invocation", "config.yaml security guard", "HERMES_PROFILE", "observation"]
timestamp: 2026-12-14T04:36:51.400609+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 5
confidence: 1
---
# Summary

The agent retrieved the model-switch skill documentation to understand how to change model tier or reasoning effort. The skill clarifies that /model-switch is an actuator over the advisory /route router, with models.yaml as the single source of truth, and warns that config.yaml cannot be written directly by file tools. This matters for correctly and safely switching models without breaking profile resolution.

## Facts
- model-switch skill is version 2.0.0 by Hermes Agent (MIT), a thin actuator over the prompt-time router (model-selection-routing / /route).
- /route is advisory only (does not switch); /model-switch applies a /route-style pick.
- Three intent categories: coding, general, research. Explicit /model-switch coding calls router.first_available_for_task("code") and writes model.provider, model.default, model.base_url via hermes config set.
- /model-switch with no argument only suggests via router._classify(last_message) and does not switch; --suggest forces suggestion and --dry-run shows the pick without writing config.
- models.yaml is the single source of truth; switch.py owns no registry/classifier; both scripts import from model-selection-routing/scripts/router.py.
- TUI re-syncs to the new model on the next prompt via _sync_agent_model_with_config; desktop/chat sessions keep their starting model.
- To escalate a tier by name: run hermes config path, then HERMES_PROFILE=<name> hermes config set model.default <provider>/<model-id> and agent.reasoning_effort high, then verify with hermes config get model.default.
- File tools cannot write config.yaml (refused with "Refusing to write to Hermes config file … security-sensitive configuration"); hermes config set is the actuator and must not be bypassed.
- hermes config path is the only proof of which profile is edited because CLI and session can resolve different profile files; escalate the main loop, not helper models like compression/compaction/title.

## Concepts
- model switching
- prompt-time router
- Hermes config
- model tiers
- skill invocation
- config.yaml security guard
- HERMES_PROFILE

## Files
- `model-selection-routing/scripts/router.py`
- `config.yaml`

_Importance: 5 · Confidence: 1_
