---
type: Search
title: Found model fallback notice logic and tests
description: Searched *.py for fallback patterns in hermes-agent
resource: agentmemory://observation/obs_muo1ujhg_e6b7e6467a64
tags: ["Model fallback", "Provider fallback", "Cooldown notice", "モデルフォールバック", "search"]
timestamp: 2026-09-30T11:56:12.961547+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Searched Python files for model fallback and retry-eligible patterns. Found the fallback notice construction in chat_completion_helpers.py and corresponding test assertions in probe_104120.py verifying that cooldown notices appear only on the first fallback transition and backoff does not compound for skipped/unconfigured entries.

## Facts
- Search matched "Model fallback" and "Primary retry eligible" patterns across 24 total matches
- agent/chat_completion_helpers.py lines 2172-2177 construct a fallback notice with model/provider names and optional "Primary retry eligible in ~N s" cooldown text
- evals/provider_fallback/probe_104120.py lines 198-201 assert fallback behavior: retry eligible notice present initially, absent on subsequent transitions, and backoff_after == 1 for unconfigured entries
- chat_completion_helpers.py sets agent._provider_fallback_active = True after buffering the fallback notice

## Concepts
- Model fallback
- Provider fallback
- Cooldown notice
- モデルフォールバック

## Files
- `/Users/davec/.hermes/hermes-agent/agent/chat_completion_helpers.py`
- `/Users/davec/.hermes/hermes-agent/evals/provider_fallback/probe_104120.py`

_Importance: 5 · Confidence: 1_
