---
type: Search
title: Grep for router/route patterns in hermes-webui Python files
description: Filesystem search across /Users/davec/hermes-webui for route-router and router-prompt references
resource: agentmemory://observation/obs_mrxdcz2k_d441d447e060
tags: ["grep recursive search", "Python route/router pattern matching", "FastAPI-style routing", "model provider resolution", "search"]
timestamp: 2026-07-23T10:29:17.322602+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 3
confidence: 1
---
# Summary

A grep search was run to locate Python files in the hermes-webui project referencing routing/prompt patterns, likely to find where router configuration or prompt routing logic lives. Results span both test suites and core API modules, indicating router-related logic is tested and implemented in the api/ directory. This helps identify entry points for investigating routing behavior.

## Facts
- Command used: grep -rln "route.*router\\|router.*prompt" /Users/davec/hermes-webui --include="*.py", excluding __pycache__ dirs, limited to first 20 results
- Exit code 0; 18 files matched the pattern
- Matched test files include test_resolve_model_provider_free_suffix.py, test_issue1699_model_cache_source_fingerprint.py, test_issue3256_context_length_default_only_guard.py, test_issue854_live_model_prefix.py, test_provider_mismatch.py, test_byok_model_dropdown.py, test_issue3405_profile_provider_resolution.py, test_issue3895_opencode_go_model_picker.py, test_title_gen_reasoning_extra_gate.py, test_issue4813_cron_model_bare_name.py, test_issue3691_model_picker_show_all.py, test_model_resolver.py, test_minimax_provider.py, test_issue1426_openrouter_free_tier_live_fetch.py, test_nous_portal_routing.py
- Matched API files: api/config.py, api/extensions.py, api/streaming.py, api/routes.py

## Concepts
- grep recursive search
- Python route/router pattern matching
- FastAPI-style routing
- model provider resolution

## Files
- `/Users/davec/hermes-webui/api/routes.py`
- `/Users/davec/hermes-webui/api/config.py`
- `/Users/davec/hermes-webui/api/streaming.py`
- `/Users/davec/hermes-webui/api/extensions.py`
- `/Users/davec/hermes-webui/tests/test_model_resolver.py`
- `/Users/davec/hermes-webui/tests/test_provider_mismatch.py`

_Importance: 3 · Confidence: 1_
