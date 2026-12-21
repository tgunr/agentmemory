---
type: Search
title: Search for "kilocode" in Hermes config reveals provider setup
description: 93 matches found in /Users/davec/.hermes/config.yaml (truncated)
resource: agentmemory://observation/obs_mtlp4ldz_c48d6cbb3987
tags: ["provider configuration", "model routing", "fallback providers", "api gateway", "context_length", "Hermes CLI config", "auxiliary models (vision, compression)", "search"]
timestamp: 2026-09-03T15:44:52.292675+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

The agent searched for "kilocode" within the Hermes configuration file and found 93 matches, of which 26 line entries were displayed before truncation. The results capture the full provider wiring: primary model, fallback chain, toolsets, agent streaming settings, and auxiliary vision/compression models all routed through Kilo Code. This reveals the operational dependencies on kilocode endpoints and model aliases.

## Facts
- Default model is kilo-auto/frontier via provider kilocode at base_url https://api.kilo.ai/api/gateway
- Default context_length is 131072; ollama_num_ctx is 65536; api_key is "not-needed"
- kilocode provider block defines api https://api.kilo.ai/api/gateway, api_key ${KILOCODE_API_KEY}, default_model kilo-auto/efficient, discover_models false, name "Kilo Code"
- Model context_length entries of 65536 exist for kilo-auto/efficient, kilo-auto/balanced, and local Ollama models (deepseek-coder-v2:16b, devstral:latest)
- fallback_providers list: kilocode/kilo-auto/free, openrouter/tencent/hy3:free, kilocode/stepfun/step-3.7-flash:free, kilocode/tencent/hy3:free
- toolsets configured: hermes-cli, web
- agent block sets guardrail_version empty, stream_processing_mode async, trace disabled
- auxiliary.vision uses kilocode with model stepfun/step-3.7-flash:free (timeouts 120 and 30)
- auxiliary.compression uses kilocode with model kilo-auto/small, timeout 120, context_length 128000
- Search returned total_count 93 and was truncated; results truncated at line 264

## Concepts
- provider configuration
- model routing
- fallback providers
- api gateway
- context_length
- Hermes CLI config
- auxiliary models (vision, compression)

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
