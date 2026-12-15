---
type: discovery
title: Inspect Hermes Profile Configurations
description: Iterating through ~/.hermes profiles to identify model and gateway settings
resource: agentmemory://observation/obs_mxmti7ic_42e83ef09d11
tags: ["LLM profile management", "API gateway configuration", "YAML configuration", "hermes profiles", "discovery"]
timestamp: 2026-12-14T05:14:01.476927+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The user executed a shell script to dump the YAML configurations for all agent profiles in the Hermes directory. This provides a clear mapping of which LLM models and API gateways are assigned to specific roles like 'designer', 'worker', or 'systems'.

## Facts
- Profiles identified: ai, cc, default, designer, ollama, systems, worker, and root.
- The root profile uses model 'subquadratic/subq-savant-1.4' via 'custom:kilocode' provider.
- Most profiles utilize the Kilo AI gateway (https://api.kilo.ai/api/gateway).
- The 'ai' profile uses 'tencent/hy3:free' from 'nous' provider.
- Context length/window varies: 'default' has 256,000; others use 'ollama_num_ctx' of 65,536.

## Concepts
- LLM profile management
- API gateway configuration
- YAML configuration
- hermes profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
