---
type: FileRead
title: Read Agent Memory config defaults and feature flags
description: Read lines 340-409 of src/config.ts; file has 454 lines and was truncated.
resource: agentmemory://observation/obs_mrto2bgr_bf5912f03feb
tags: ["Agent Memory configuration", "environment variable flags", "LLM provider detection", "observation compression", "context injection", "consolidation decay", "standalone MCP", "fileread"]
timestamp: 2026-07-20T20:17:51.237594+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The tool read a middle section of Agent Memory's TypeScript config file, exposing default timeouts, consolidation behavior, LLM provider detection, and optional features. These defaults matter because they determine background capture, recall behavior, context injection, and standalone MCP behavior without changing code.

## Facts
- Read /Volumes/AI/agentmemory/src/config.ts with offset 340 and limit 70, showing lines 340-409 of 454 total lines; file size 15931 bytes and output truncated, with a hint to continue at offset=410.
- FOLLOWUP_WINDOW_DEFAULT_SECONDS is 30, and getFollowupWindowSeconds reads AGENTMEMORY_FOLLOWUP_WINDOW_SECONDS through safeParseInt and getMergedEnv.
- isConsolidationEnabled treats CONSOLIDATION_ENABLED as false for "false" or "0" and true for "true" or "1"; otherwise it falls back to hasLLMProviderConfigured.
- hasLLMProviderConfigured ignores provider "noop" and checks AGENTMEMORY_PROVIDER, OPENAI_API_KEY with OPENAI_API_KEY_FOR_LLM not false, ANTHROPIC_API_KEY, OPENROUTER_API_KEY, GEMINI_API_KEY, GOOGLE_API_KEY, MINIMAX_API_KEY, OPENAI_BASE_URL, or provider agent-sdk.
- isAutoCompressEnabled is true only when AGENTMEMORY_AUTO_COMPRESS is "true"; per comment it is off by default since version 0.8.8, with observations captured and indexed via synthetic zero-LLM compression when disabled, and users wanting richer LLM summaries can enable it in ~/.agentmemory/.env but should expect higher token usage with session tool-use frequency.
- isContextInjectionEnabled is true only when AGENTMEMORY_INJECT_CONTEXT is "true"; per comment it is off by default since 0.8.10, hooks still POST observations for background capture but do not write context to stdout unless opted in with a loud startup warning, and comments note this reduces repeated context blobs in every tool turn.
- getConsolidationDecayDays uses safeParseInt on CONSOLIDATION_DECAY_DAYS with default 30.
- isStandaloneMcp is true only when STANDALONE_MCP is "true"; getStandalonePersistPath begins reading the environment and was truncated before its return value was shown.

## Concepts
- Agent Memory configuration
- environment variable flags
- LLM provider detection
- observation compression
- context injection
- consolidation decay
- standalone MCP

## Files
- `/Volumes/AI/agentmemory/src/config.ts`

_Importance: 3 · Confidence: 1_
