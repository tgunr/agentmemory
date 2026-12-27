---
type: FileRead
title: Read agentmemory config key validation and env hydration
description: Lines 95-125 of ~/MCP_Local/agentmemory/src/config.ts
resource: agentmemory://observation/obs_mwusa1l7_a787c024bea8
tags: ["API key validation", "environment variable hydration", "OpenAI base URL", "placeholder key detection", "agentmemory", "fileread"]
timestamp: 2026-11-24T14:22:08.011522+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 2
confidence: 1
---
# Summary

A terminal read of agentmemory's config.ts exposed the API key validity logic and .env hydration behavior. This matters because raw process.env readers were previously skipping .env-only variables, now addressed by hydrating unset keys at boot.

## Facts
- Config defines key validation helpers that reject falsy values, values ending in "...", entries in PLACEHOLDER_KEY_VALUES, and placeholder-looking values after stripping "-" and "_" via an /^x+$/ test.
- hasRealOpenAIKey requires a non-empty trimmed OPENAI_API_KEY when OPENAI_BASE_URL starts with "http://" (case-insensitive); otherwise it falls back to hasRealKey on OPENAI_API_KEY.
- isRealProviderKey routes OPENAI_API_KEY through hasRealOpenAIKey and all other keys through hasRealKey(env[key]).
- hydrateProcessEnvFromFile copies loadEnvFile() entries into process.env only when the key is unset, preserving process.env precedence and the getMergedEnv file-then-process.env order; the comment notes .env-only values were silently ignored by modules reading raw process.env.

## Concepts
- API key validation
- environment variable hydration
- OpenAI base URL
- placeholder key detection
- agentmemory

## Files
- `~/MCP_Local/agentmemory/src/config.ts`

_Importance: 2 · Confidence: 1_
