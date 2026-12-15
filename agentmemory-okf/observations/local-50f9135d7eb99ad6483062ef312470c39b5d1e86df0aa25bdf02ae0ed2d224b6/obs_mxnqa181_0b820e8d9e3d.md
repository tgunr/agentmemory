---
type: Search
title: Search for model configuration and fallback logic
description: Searching for models.yaml and fallback patterns
resource: agentmemory://observation/obs_mxnqa181_0b820e8d9e3d
tags: ["model registry", "provider fallback", "externalized configuration", "routing logic", "search"]
timestamp: 2026-12-14T20:31:27.409832+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

Searched for configuration patterns related to model selection and fallback mechanisms. Discovered that `models.yaml` serves as the externalized registry and that `scripts/router.py` manages the routing logic including provider fallbacks.

## Facts
- The model registry is defined in `models.yaml`
- The router reads `models.yaml` on every call without caching
- The router script is located at `scripts/router.py`
- Fallback logic is implemented to handle unreachable providers (e.g., Ollama API)

## Concepts
- model registry
- provider fallback
- externalized configuration
- routing logic

## Files
- `/Users/davec/.hermes/shared-skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Users/davec/.hermes/shared-skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `/Users/davec/.hermes/shared-skills/autonomous-ai-agents/model-selection-routing/references/capability-scoring.md`

_Importance: 5 · Confidence: 1_
