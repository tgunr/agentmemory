---
type: CommandRun
title: Inspect provider key validation and provider factory
description: Read hasRealOpenAIKey/isRealProviderKey in config.ts and provider switch in providers/index.ts
resource: agentmemory://observation/obs_mxucsoeg_6276ca21f9a6
tags: ["provider factory", "API key validation", "OpenAI-compatible endpoints", "commandrun"]
timestamp: 2026-12-19T11:48:25.864295+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

The command inspected two related areas: provider API-key realism checks in config.ts and provider construction in providers/index.ts. It confirms OpenAI key handling depends on whether OPENAI_BASE_URL is an http URL, while the factory maps gemini, openrouter, openai, noop, and agent-sdk/default to their respective providers.

## Facts
- src/config.ts defines hasRealOpenAIKey: if OPENAI_BASE_URL starts with http://, require a non-empty OPENAI_API_KEY; otherwise use hasRealKey(OPENAI_API_KEY).
- src/config.ts defines isRealProviderKey, which delegates OPENAI_API_KEY to hasRealOpenAIKey and all other keys to hasRealKey(env[key]).
- src/providers/index.ts gemini case accepts GEMINI_API_KEY or GOOGLE_API_KEY and constructs OpenRouterProvider using Google's OpenAI-compatible endpoint.
- src/providers/index.ts openrouter case requires OPENROUTER_API_KEY; openai case requires OPENAI_API_KEY and passes config.baseURL.
- src/providers/index.ts noop returns NoopProvider; agent-sdk and default return AgentSDKProvider.

## Concepts
- provider factory
- API key validation
- OpenAI-compatible endpoints

## Files
- `src/config.ts`
- `src/providers/index.ts`

_Importance: 4 · Confidence: 1_
