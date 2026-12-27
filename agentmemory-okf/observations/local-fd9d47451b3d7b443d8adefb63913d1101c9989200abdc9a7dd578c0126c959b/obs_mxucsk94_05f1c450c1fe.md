---
type: CommandRun
title: Inspect isRealProviderKey and OpenAIProvider usage
description: Code exploration in agentmemory repo
resource: agentmemory://observation/obs_mxucsk94_05f1c450c1fe
tags: ["provider key validation", "environment hydration", "OpenAI provider", "commandrun"]
timestamp: 2026-12-19T11:48:20.488930+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A grep command located the isRealProviderKey helper and the OpenAIProvider constructor call site. The helper delegates to hasRealOpenAIKey for OpenAI keys and hasRealKey for all other provider keys, while process.env hydration from the .env file occurs separately.

## Facts
- isRealProviderKey is defined in src/config.ts at lines 108-113, returning hasRealOpenAIKey(env) for OPENAI_API_KEY and hasRealKey(env[key]) otherwise
- OpenAIProvider is instantiated in src/providers/index.ts at line 125
- hydrateProcessEnvFromFile is defined in src/config.ts at line 121, copying ~/.agentmemory/.env vars into process.env when unset

## Concepts
- provider key validation
- environment hydration
- OpenAI provider

## Files
- `src/config.ts`
- `src/providers/index.ts`

_Importance: 3 · Confidence: 1_
