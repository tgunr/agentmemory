---
type: Observation
title: model-switch skill documentation viewed
description: skill_view for name: model-switch
resource: agentmemory://observation/obs_mtlpc4lk_17821cb6399f
tags: ["model-switch", "model-selection-routing", "thin actuator pattern", "provider fallback / availability checking", "model registry (models.yaml)", "observation"]
timestamp: 2026-09-03T15:50:43.780884+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The user viewed the documentation for the model-switch skill, which reconciles two previously duplicated commands: /route (advisory scorer/classifier, does not switch) and /model-switch (actuator that applies a /route-style pick). The skill delegates all model selection logic to the router in model-selection-routing, with models.yaml as the single source of truth for providers, priorities, and registry data.

## Facts
- model-switch is a thin actuator over /route (model-selection-routing); the router owns the registry + classifier, this skill applies the pick
- models.yaml is the single source of truth; switch.py owns no registry or classifier, both import from model-selection-routing/scripts/router.py
- Three intent categories: coding, general, research; explicit category switches immediately, no argument suggests only
- first_available_for_task walks provider_priority and each provider's priorities.<task> list, returning the first entry whose provider is available
- Provider availability: ollama-launch checks installed models via /api/tags; kilocode/openrouter check API key env vars in ~/.hermes/.env; nous probes /models endpoint reachability
- Wired via quick_commands in config.yaml, plus zero-token commands /coding, /general, /research
- TUI re-syncs to new model on next prompt via _sync_agent_model_with_config

## Concepts
- model-switch
- model-selection-routing
- thin actuator pattern
- provider fallback / availability checking
- model registry (models.yaml)

## Files
- `model-selection-routing/models.yaml`
- `model-selection-routing/scripts/router.py`
- `switch.py`
- `~/.hermes/.env`
- `config.yaml`

_Importance: 5 · Confidence: 1_
