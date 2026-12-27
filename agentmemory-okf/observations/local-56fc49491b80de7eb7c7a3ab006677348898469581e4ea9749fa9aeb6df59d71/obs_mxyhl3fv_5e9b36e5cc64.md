---
type: discovery
title: Hermes config provider inventory (subq, kilocode)
description: Inspected ~/.hermes/config.yaml and ~/.hermes/.env for API keys, base URLs, subq references
resource: agentmemory://observation/obs_mxyhl3fv_5e9b36e5cc64
tags: ["Hermes configuration", "provider configuration", "subq provider", "kilocode provider", "API key environment variables", "discovery"]
timestamp: 2026-12-22T09:13:34.891832+00:00
source: agentmemory
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
importance: 4
confidence: 1
---
# Summary

Inspected Hermes configuration to map configured providers and credentials. Two named providers are configured: subq (SubQ, api.subq.ai) and kilocode (api.kilo.ai gateway), with model identifiers spanning subq-savant-1.4/1.5 and subq-snap-1.2. Secrets were redacted in output.

## Facts
- ~/.hermes/config.yaml contains many model entries with empty api_key/base_url fields
- Model identifier "subquadratic/subq-savant-1.4" appears repeatedly across config
- Line 299-300: provider "subq" with model "subq-savant-latest"
- Line 689: default model "subquadratic/subq-savant-1.5"; line 691 base_url "https://api.kilo.ai/api/gateway"
- Lines 863-876: subq provider block: api https://api.subq.ai/v1, api_key ${SUBQ_API_KEY}, default_model subq-savant-latest, models subq-savant-latest and subq-snap-1.2, name SubQ
- Line 884: kilocode provider api_key ${KILOCODE_API_KEY}
- ~/.hermes/.env defines SUBQ_API_KEY (value redacted)

## Concepts
- Hermes configuration
- provider configuration
- subq provider
- kilocode provider
- API key environment variables

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/.env`

_Importance: 4 · Confidence: 1_
