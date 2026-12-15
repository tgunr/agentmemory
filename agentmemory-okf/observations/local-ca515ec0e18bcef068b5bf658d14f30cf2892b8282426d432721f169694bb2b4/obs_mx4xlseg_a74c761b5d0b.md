---
type: discovery
title: Discovery of model-switch skill
description: Information about the model-switch actuator and routing logic
resource: agentmemory://observation/obs_mx4xlseg_a74c761b5d0b
tags: ["model routing", "actuator pattern", "configuration management", "model-selection-routing", "discovery"]
timestamp: 2026-12-01T16:48:55.816381+00:00
source: agentmemory
session_id: local-ca515ec0e18bcef068b5bf658d14f30cf2892b8282426d432721f169694bb2b4
importance: 5
confidence: 1
---
# Summary

The agent discovered the `model-switch` skill, which provides a structured way to change model tiers and reasoning effort. This skill reconciles the advisory `/route` command with an actionable `/model-switch` actuator using a centralized router configuration.

## Facts
- The `model-switch` skill is an actuator that switches the active model to coding, general, or research categories.
- It uses `model-selection-routing/scripts/router.py` as the single source of truth for model selection.
- Commands like `/model-switch coding` trigger `hermes config set` to update provider, model ID, and base URL.
- Direct file editing of `config.yaml` is prohibited by security design; only `hermes config set` should be used.
- The `/model-switch` command without arguments acts as a suggestion/classifier rather than a switch.

## Concepts
- model routing
- actuator pattern
- configuration management
- model-selection-routing

## Files
- `model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
