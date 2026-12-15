---
type: FileRead
title: Read gateway run.py snippet
description: Inspecting credential pool and fallback provider resolution
resource: agentmemory://observation/obs_mtbetltw_11cbd570c789
tags: ["credential pool resolution", "fallback provider chain", "runtime configuration loading", "fileread"]
timestamp: 2026-08-27T10:58:41.727269+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

The user is inspecting the gateway's runtime logic, specifically how credentials and fallback providers are resolved. This is part of understanding the provider orchestration and fallback mechanism.

## Facts
- Function `_credential_pool_for_provider` resolves credential pools via `_resolve_runtime_agent_kwargs_for_provider`.
- Function `_try_resolve_fallback_provider` utilizes `_load_gateway_runtime_config` and `get_fallback_chain` to resolve fallback providers.
- Fallback resolution includes managed overlay, variable expansion, and root-model normalization.

## Concepts
- credential pool resolution
- fallback provider chain
- runtime configuration loading

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
