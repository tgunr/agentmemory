---
type: discovery
title: Skill Discovery: model-switch
description: Inspection of the model-switch skill documentation
resource: agentmemory://observation/obs_mx842d4u_de7bf60f3130
tags: ["model routing", "intent categories", "actuator pattern", "configuration management", "model-switch", "discovery"]
timestamp: 2026-12-03T22:13:05.406715+00:00
source: agentmemory
session_id: local-227287bb3c31dc937d851072a3c5aa92fb5ee9a921f912e5e8e136e39d98c070
importance: 5
confidence: 1
---
# Summary

The agent inspected the `model-switch` skill to understand how to change model tiers and reasoning effort. This reveals the mechanism for switching models via intent categories and the security constraints preventing direct modification of `config.yaml`.

## Facts
- The `model-switch` skill is an actuator for the `model-selection-routing` system.
- It switches between three intent categories: coding, general, and research.
- The `models.yaml` file in the router package is the single source of truth for model definitions.
- Switching is performed via `hermes config set` rather than direct file editing to ensure security.
- Command `/model-switch` (no args) is advisory/suggestive; `/model-switch [category]` is an explicit switch.

## Concepts
- model routing
- intent categories
- actuator pattern
- configuration management
- model-switch

## Files
- `model-selection-routing/scripts/router.py`

_Importance: 5 · Confidence: 1_
