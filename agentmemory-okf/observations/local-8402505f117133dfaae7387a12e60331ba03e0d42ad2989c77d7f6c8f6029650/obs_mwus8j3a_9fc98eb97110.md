---
type: CommandRun
title: Read agentmemory config provider detection
description: Inspected lines 231-290 of ~/MCP_Local/agentmemory/src/config.ts via sed
resource: agentmemory://observation/obs_mwus8j3a_9fc98eb97110
tags: ["agentmemory", "LLM provider configuration", "zero-LLM mode", "environment variables", "Stop-hook recursion", "claude-agent-sdk", "commandrun"]
timestamp: 2026-11-24T14:20:57.382667+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

Inspecting agentmemory's config.ts revealed how LLM providers are selected from environment variables and how zero-LLM fallback is enforced. This is relevant for understanding runtime behavior, provider defaults, and the risk of SDK-child recursion.

## Facts
- The command printed lines 231-290 of ~/MCP_Local/agentmemory/src/config.ts and completed successfully.
- detectProvider(env) resolves a ProviderConfig from environment variables, with maxTokens defaulting to 4096.
- It uses selectedLlmProviderValue and llmProviderHasKey; if a selected provider is invalid or lacks a key, it emits a zero-LLM notice and returns a noop provider.
- Supported selected providers are openai, minimax, anthropic, gemini, and openrouter, with defaults: OPENAI_MODEL=gpt-5.6-luna, MINIMAX_MODEL=MiniMax-M3, ANTHROPIC_MODEL=claude-sonnet-5, GEMINI_MODEL=gemini-3.7-flash, and OPENROUTER_MODEL=anthropic/claude-sonnet-5.
- warnIfPremiumModel is called for OPENAI_MODEL and OPENROUTER_MODEL.
- For gemini, if GEMINI_API_KEY is absent it warns that GOOGLE_API_KEY was detected and should be treated as GEMINI_API_KEY, with guidance to set GEMINI_API_KEY in ~/.agentmemory/.env.
- When no LLM provider is selected and AGENTMEMORY_ALLOW_AGENT_SDK is not true, it writes a zero-LLM notice: no LLM compression or summaries, and no session content leaves the machine for an LLM; search uses BM25 plus any configured embedding provider, with EMBEDDING_PROVIDER=local running on-device.
- It advises setting AGENTMEMORY_LLM_PROVIDER to anthropic, openai, gemini, openrouter, or minimax plus that provider's key in ~/.agentmemory/.env.
- If AGENTMEMORY_ALLOW_AGENT_SDK=true, it warns that the SDK fallback spawns @anthropic-ai/claude-agent-sdk child sessions that can trigger a Stop-hook recursion loop and that an SDK-child env marker blocks re-entry.

## Concepts
- agentmemory
- LLM provider configuration
- zero-LLM mode
- environment variables
- Stop-hook recursion
- claude-agent-sdk

## Files
- `~/MCP_Local/agentmemory/src/config.ts`

_Importance: 2 · Confidence: 1_
