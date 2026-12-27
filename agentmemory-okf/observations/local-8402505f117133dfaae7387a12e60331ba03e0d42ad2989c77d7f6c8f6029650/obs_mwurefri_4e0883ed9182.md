---
type: FileRead
title: AgentMemory env config: LLM compression requires AGENTMEMORY_LLM_PROVIDER
description: references/env-config.md from agent-memory-infrastructure skill
resource: agentmemory://observation/obs_mwurefri_4e0883ed9182
tags: ["AgentMemory compression", "LLM provider configuration", "noop mode", "fileread"]
timestamp: 2026-11-24T13:57:33.390511+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Read the env-config reference documenting that AgentMemory needs AGENTMEMORY_LLM_PROVIDER=openai alongside an API key to perform real LLM compression; otherwise it silently runs in noop mode. It also lists detection order, optional overrides, the stderr verification warning, and the restart procedure.

## Facts
- AGENTMEMORY_LLM_PROVIDER=openai is required for LLM-backed compression; without it AgentMemory runs in noop mode.
- In noop mode, observations use zero-LLM synthetic compression and mem::compress calls silently fail (parse_failed/compression_failed).
- Provider detection order: OPENAI_API_KEY → MINIMAX_API_KEY → ANTHROPIC_API_KEY → GEMINI_API_KEY → OPENROUTER_API_KEY → noop.
- Required pair: AGENTMEMORY_LLM_PROVIDER=openai and OPENAI_API_KEY=<key>.
- Optional overrides: OPENAI_BASE_URL, OPENAI_MODEL, AGENTMEMORY_LLM_TIMEOUT_MS.
- Missing provider prints stderr warning: "[agentmemory] Found OPENAI_API_KEY, but agentmemory sends nothing to an LLM provider until you choose one for it."
- .env changes require launchctl unload → kill processes → launchctl load to take effect.
- compression/retry endpoint is POST-only and exists only in v0.9.32+.

## Concepts
- AgentMemory compression
- LLM provider configuration
- noop mode

## Files
- `references/env-config.md`

_Importance: 5 · Confidence: 1_
