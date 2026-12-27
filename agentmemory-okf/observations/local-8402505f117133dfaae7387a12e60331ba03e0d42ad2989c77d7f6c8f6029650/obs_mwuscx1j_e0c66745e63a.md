---
type: Search
title: AgentMemory LLM provider configuration for compression
description: references/env-config.md viewed via skill_view
resource: agentmemory://observation/obs_mwuscx1j_e0c66745e63a
tags: ["AgentMemory", "LLM provider configuration", "environment variables", ".env", "compression noop mode", "search"]
timestamp: 2026-11-24T14:24:22.087948+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

The agent retrieved the env-config.md skill file documenting AgentMemory's LLM-backed compression requirements. The essential finding is that AGENTMEMORY_LLM_PROVIDER must be explicitly set (e.g., to openai) together with OPENAI_API_KEY, otherwise compression silently fails in noop mode. A launchctl restart is required for .env changes to take effect, and the compression retry endpoint is POST-only in v0.9.32+.

## Facts
- AGENTMEMORY_LLM_PROVIDER=openai is required for AgentMemory to call an LLM for compression
- Without the provider key, OPENAI_API_KEY may be set but AgentMemory runs in noop mode and mem::compress silently fails with parse_failed/compression_failed
- Provider detection order: OPENAI_API_KEY → MINIMAX_API_KEY → ANTHROPIC_API_KEY → GEMINI_API_KEY → OPENROUTER_API_KEY → noop
- Optional overrides: OPENAI_BASE_URL, OPENAI_MODEL, AGENTMEMORY_LLM_TIMEOUT_MS
- .env changes require restart via launchctl unload → kill processes → launchctl load
- /agentmemory/compression/retry is POST-only and exists only in v0.9.32+

## Concepts
- AgentMemory
- LLM provider configuration
- environment variables
- .env
- compression noop mode

## Files
- `references/env-config.md`

_Importance: 4 · Confidence: 1_
