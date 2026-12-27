---
type: CommandRun
title: Searched AGENTMEMORY_LLM_PROVIDER references in src/config.ts
description: Terminal grep inspection of LLM provider config validation
resource: agentmemory://observation/obs_mxucnav8_c4ae9a195987
tags: ["LLM provider configuration", "environment variable validation", "config.ts", "commandrun"]
timestamp: 2026-12-19T11:44:15.044092+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A terminal command inspected src/config.ts to identify how AGENTMEMORY_LLM_PROVIDER is read, validated, and documented. The output shows the env var is parsed at line 185, validated against known providers with error messages around lines 201-212, and listed in help text at line 281 alongside provider names including anthropic found at line 161. This matters because it confirms the supported LLM providers and the configuration validation logic for agentmemory LLM summaries and compression.

## Facts
- Command ran in /opt/mcp/agentmemory searching src/config.ts for AGENTMEMORY_LLM_PROVIDER and provider name literals
- Line 185 returns trimmed lowercase AGENTMEMORY_LLM_PROVIDER env value
- Lines 201-212 contain validation messages for unknown provider and missing API key
- Line 281 help text lists known providers: anthropic, openai, gemini, openrouter, minimax
- Line 161 contains quoted provider name "anthropic"
- Exit code 0, status ok, duration 1636ms

## Concepts
- LLM provider configuration
- environment variable validation
- config.ts

## Files
- `src/config.ts`

_Importance: 4 · Confidence: 1_
