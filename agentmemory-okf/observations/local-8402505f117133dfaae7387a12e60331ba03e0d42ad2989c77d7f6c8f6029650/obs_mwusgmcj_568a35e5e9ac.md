---
type: FileRead
title: Viewed AgentMemory env configuration reference
description: references/env-config.md via skill_view tool
resource: agentmemory://observation/obs_mwusgmcj_568a35e5e9ac
tags: ["AgentMemory LLM provider configuration", "env-config", "noop mode compression failure", "fileread"]
timestamp: 2026-11-24T14:27:14.851955+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 1
---
# Summary

Read references/env-config.md describing required .env settings for AgentMemory LLM-backed compression. The key finding is that AGENTMEMORY_LLM_PROVIDER must be explicitly set (e.g., openai) alongside OPENAI_API_KEY; otherwise AgentMemory runs in noop mode where all mem::compress calls silently fail. The doc also lists Kilo model IDs, verification steps via stderr warnings, and restart requirements for config changes to take effect.

## Facts
- AGENTMEMORY_LLM_PROVIDER=openai is required for LLM-backed compression
- Detection order: OPENAI_API_KEY → MINIMAX_API_KEY → ANTHROPIC_API_KEY → GEMINI_API_KEY → OPENROUTER_API_KEY → noop
- Kilo model IDs do NOT carry kilo/ prefix; kilo-auto/small and kilo-auto/free work
- .env changes require restart via launchctl unload → kill processes → launchctl load
- compression/retry endpoint is POST-only, exists only in v0.9.32+

## Concepts
- AgentMemory LLM provider configuration
- env-config
- noop mode compression failure

## Files
- `references/env-config.md`

_Importance: 5 · Confidence: 1_
