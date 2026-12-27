---
type: CommandRun
title: Inspected model-switch skill and Hermes config
description: Terminal command listing router.py, grepping model/provider references, and printing config model block
resource: agentmemory://observation/obs_mtlmvvjl_1645dc537a1d
tags: ["model selection routing", "Ollama API /api/tags", "provider availability probing", "Hermes config.yaml", "model registry", "commandrun"]
timestamp: 2026-09-03T14:42:06.318203+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the model-selection-routing skill, confirming router.py reads models.yaml and overlays live Ollama models via /api/tags. Provider availability is probed in _provider_available, with hosted providers like kilocode and nous treated as non-local. The Hermes config.yaml shows default model kilo-auto/efficient served by kilocode at https://api.kilo.ai/api/gateway with 131072 context length, and four configured providers.

## Facts
- Scripts directory ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/ contains __pycache__ and router.py
- router.py uses models.yaml as model registry, overlays live Ollama API model list at call time
- _CONFIG_PATH = _SKILL_DIR / "models.yaml" in router.py
- Hermes provider keys stored in ~/.hermes/.env; standalone python does not inherit env
- router.py _fetch_ollama_models queries Ollama /api/tags endpoint
- router.py _provider_available checks provider readiness, probes nous /models
- Hermes config model default: kilo-auto/efficient, provider: kilocode, base_url: https://api.kilo.ai/api/gateway
- Hermes config context_length: 131072, ollama_num_ctx: 65536, api_key: not-needed
- Configured providers: ollama-launch, apple-fm, llamacpp, kilocode

## Concepts
- model selection routing
- Ollama API /api/tags
- provider availability probing
- Hermes config.yaml
- model registry

## Files
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/models.yaml`
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
