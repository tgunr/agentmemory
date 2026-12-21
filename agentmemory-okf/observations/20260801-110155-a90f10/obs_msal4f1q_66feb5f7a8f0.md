---
type: CommandRun
title: Searched Hermes provider/API config and runtime provider code
description: Grep inspection of hermes_cli/config.py and hermes_cli/runtime_provider.py
resource: agentmemory://observation/obs_msal4f1q_66feb5f7a8f0
tags: ["Hermes CLI configuration", "provider configuration", "fallback providers", "OpenAI-compatible base_url", "API key resolution", "runtime_provider", "custom_providers", "model catalog", "commandrun"]
timestamp: 2026-08-01T16:27:35.336594+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

A terminal grep was run to understand how Hermes CLI loads provider and API credentials and how runtime provider code consumes them. The inspection found defaults for providers and fallback_providers, custom-provider base_url and api_key handling, and runtime imports for credential resolution and compatible custom providers. The runtime_provider.py output was truncated, so full class and function definitions remain uninspected.

## Facts
- In /Volumes/AI/hermes-agent/hermes_cli/config.py, defaults include providers as an empty object at line 964 and fallback_providers as an empty list at line 965.
- Custom provider configuration around line 1561 defines base_url as a direct OpenAI-compatible endpoint that takes precedence over the provider, and api_key that falls back to OPENAI_API_KEY; additional api_key fields appear from line 1571 through line 1724.
- Line 1510 includes provider_filter for showing models only from selected providers, with examples such as anthropic and amazon.
- Delegation configuration around lines 2190-2191 includes api_key, base_url, and api_mode; api_mode is described as a wire protocol such as chat_completions, and api_key falls back to OPENAI_API_KEY.
- The model catalog URL at line 2802 is https://hermes-agent.nousresearch.com/docs/api/model-catalog.json.
- config.py contains notes around lines 101 and 128 that auxiliary providers, fallback chain, and model settings may be IGNORED in some contexts.
- Lines 4482 and 4495 discuss nested setting updates such as providers.1 and warn about destroying list-typed config like custom_providers.
- /Volumes/AI/hermes-agent/hermes_cli/runtime_provider.py imports resolve_api_key_provider_credentials and get_compatible_custom_providers, plus utils helpers base_url_host_matches, base_url_hostname, and env_int; line 43 begins _getenv.
- The runtime_provider.py output was truncated after the initial import and _getenv lines, so class and function definitions beyond that point were not captured.

## Concepts
- Hermes CLI configuration
- provider configuration
- fallback providers
- OpenAI-compatible base_url
- API key resolution
- runtime_provider
- custom_providers
- model catalog

## Files
- `/Volumes/AI/hermes-agent/hermes_cli/config.py`
- `/Volumes/AI/hermes-agent/hermes_cli/runtime_provider.py`

_Importance: 3 · Confidence: 1_
