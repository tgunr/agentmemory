---
type: Search
title: Found llamacpp provider and localhost base_url references across hermes-webui
description: search_files over /Users/davec for qwen2.5 model, ports 9091/8080, llamacpp, custom:llamacpp, and 127.0.0.1 base_url
resource: agentmemory://observation/obs_mtk4vw2n_17ff82c87702
tags: ["llamacpp provider", "custom_providers configuration", "base_url localhost", "model resolver", "search"]
timestamp: 2026-09-02T13:30:27.741154+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

A file search for llamacpp-related provider configuration and localhost server URLs surfaced 20 matches concentrated in hermes-webui. The results confirm the llamacpp provider is integrated via custom_providers in api/config.py, recognized in streaming.py provider routing, and exercised across multiple test files for model resolution, profile switching, and local server model ID preservation. Most test base_urls point to 127.0.0.1:8080, consistent with a local llama.cpp-compatible OpenAI endpoint.

## Facts
- Total 20 matches found across multiple files
- hermes-webui/api/streaming.py line 5208: provider_id check includes "llamacpp" and "llama.cpp"
- hermes-webui/api/config.py line 2399: "llamacpp" listed under custom_providers
- Tests reference base_url "http://127.0.0.1:8080/v1" in test_model_resolver.py and test_issue1106_custom_providers_models.py
- Tests reference "http://127.0.0.1:8080/openai" in test_issue1625_local_server_model_id_preservation.py
- test_profile_switch_1200.py uses custom_providers with llamacpp api_key "work-key"
- test_issue1384_local_provider.py uses base_url http://127.0.0.1:11434/v1 (ollama-style)

## Concepts
- llamacpp provider
- custom_providers configuration
- base_url localhost
- model resolver

## Files
- `/Users/davec/hermes-webui/api/streaming.py`
- `/Users/davec/hermes-webui/api/config.py`
- `/Users/davec/hermes-webui/tests/test_model_resolver.py`
- `/Users/davec/hermes-webui/tests/test_profile_switch_1200.py`
- `/Users/davec/hermes-webui/tests/test_reasoning_content_replay.py`
- `/Users/davec/hermes-webui/tests/test_issue1625_local_server_model_id_preservation.py`
- `/Users/davec/hermes-webui/tests/test_issue1384_local_provider.py`
- `/Users/davec/hermes-webui/tests/test_issue1106_custom_providers_models.py`

_Importance: 4 · Confidence: 1_
