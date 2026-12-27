---
type: Search
title: Searched Python files for OpenRouter, decisions, state, and limit patterns
description: search_files tool scanned /Users/davec/.hermes/hermes-agent/agent/*.py
resource: agentmemory://observation/obs_mv2isl6h_8a8ed0dcd0e9
tags: ["OpenRouter provider integration", "rate limit state", "code search pattern matching", "search"]
timestamp: 2026-10-10T14:59:21.781041+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A content search across the agent Python package identified widespread OpenRouter integration, rate-limit state handling, and numeric limits (8000) used for string truncation, thinking budgets, and image dimensions. The results surface key integration points for reasoning about OpenRouter-specific behavior, shared rate-limit state persistence, and catalog lookups.

## Facts
- 12 Python files matched the pattern OPENROUTER|openrouter|Decisions|decisions_url|8000|state.*limit|limit.*state
- credential_pool_model_cooldowns.py defines limit_state() returning Optional[dict]
- reasoning_promotion.py checks provider == "openrouter" or base_url_host_matches("openrouter.ai")
- api_request_hooks.py uses max_string: int = 8000 as a default parameter
- rate_limit_tracker.py parses and formats RateLimitState from response headers
- models_dev.py defines _OPENROUTER_CATALOG_PROVIDERS and _openrouter_catalog_lookup_base()
- agent_runtime_helpers.py checks _is_openrouter_url() for fallback activation and transient errors
- anthropic_adapter.py THINKING_BUDGET maps effort levels to token budgets (8000 default)
- conversation_compression.py try_shrink_image_parts_in_messages uses max_dimension: int = 8000
- nous_rate_guard.py writes/reads Nous Portal rate limit state to a shared file across sessions
- agent_init.py branches on agent.provider == "openrouter" or agent._is_openrouter_url()
- auxiliary_structured_output.py notes capability is per model on aggregators including openrouter.ai

## Concepts
- OpenRouter provider integration
- rate limit state
- code search pattern matching

## Files
- `/Users/davec/.hermes/hermes-agent/agent/credential_pool_model_cooldowns.py`
- `/Users/davec/.hermes/hermes-agent/agent/reasoning_promotion.py`
- `/Users/davec/.hermes/hermes-agent/agent/api_request_hooks.py`
- `/Users/davec/.hermes/hermes-agent/agent/rate_limit_tracker.py`
- `/Users/davec/.hermes/hermes-agent/agent/models_dev.py`
- `/Users/davec/.hermes/hermes-agent/agent/initiate_setup_facts.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_runtime_helpers.py`
- `/Users/davec/.hermes/hermes-agent/agent/auxiliary_structured_output.py`
- `/Users/davec/.hermes/hermes-agent/agent/anthropic_adapter.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/agent/nous_rate_guard.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`

_Importance: 4 · Confidence: 1_
