---
type: Search
title: Search for provider and builtin references across agent Python files
description: Searched *.py in /Users/davec/.hermes/hermes-agent/agent for provider|class .*Provider|builtin|built_in|MEMORY.md patterns
resource: agentmemory://observation/obs_mtbk6gkb_e12f31300ff0
tags: ["provider pattern", "builtins pruning", "provider auth state", "curator review fork", "cross-provider tool_calls", "search"]
timestamp: 2026-08-27T13:28:39.513022+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

A file content search was performed across the agent directory for provider and builtin-related patterns. The results reveal a provider abstraction pattern used throughout the codebase, with curator.py managing builtins pruning and provider/model resolution, billing_usage.py fetching provider auth state, and gemini_native_adapter.py handling provider prefix stripping and cross-provider tool call fallbacks. This indicates a multi-provider LLM architecture with configurable builtins and per-slot credentials.

## Facts
- Search returned 30 total matches across multiple Python files
- curator.py has extensive matches including get_prune_builtins() at line 192, prune_builtins config at line 201, and provider/model resolution at line 1783
- billing_usage.py calls get_provider_auth_state("nous") at line 238 to retrieve access_token
- gemini_native_adapter.py strips Gemini's provider prefix from aggregator-style model ids at line 54 and handles cross-provider tool_calls fallback at line 354
- native_compaction.py references provider-owned boundaries at line 161 and provider error structured rejection at line 434
- secret_scope.py mentions .env files with provider keys and platform tokens at line 4

## Concepts
- provider pattern
- builtins pruning
- provider auth state
- curator review fork
- cross-provider tool_calls

## Files
- `/Users/davec/.hermes/hermes-agent/agent/curator.py`
- `/Users/davec/.hermes/hermes-agent/agent/billing_usage.py`
- `/Users/davec/.hermes/hermes-agent/agent/gemini_native_adapter.py`
- `/Users/davec/.hermes/hermes-agent/agent/native_compaction.py`
- `/Users/davec/.hermes/hermes-agent/agent/secret_scope.py`

_Importance: 5 · Confidence: 1_
