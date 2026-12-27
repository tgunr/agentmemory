---
type: Search
title: Env-loading patterns in agentmemory config.ts
description: grep for getEnvVar/dotenv/loadEnv/.env in ~/MCP_Local/agentmemory/src/config.ts
resource: agentmemory://observation/obs_mwus7mqw_4f5717b8bea4
tags: ["environment configuration", ".env loading", "process.env hydration", "LLM provider config", "search"]
timestamp: 2026-11-24T14:20:15.464672+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Inspected config.ts env-handling. The module reads ~/.agentmemory/.env, memoizes it, hydrates unset process.env keys at boot, and exposes getMergedEnv() with file/process/overrides precedence. LLM providers are configured via AGENTMEMORY_LLM_PROVIDER plus per-provider API keys in .env.

## Facts
- DATA_DIR = process.env["AGENTMEMORY_DATA_DIR"] || ~/.agentmemory
- ENV_FILE = process.env["AGENTMEMORY_ENV_FILE"] || ~/.agentmemory/.env
- loadEnvFile() parses .env, memoized for process lifetime; __resetEnvCache() clears memo for tests
- Hydration copies .env vars into process.env only when key is currently unset, preserving process.env precedence
- getMergedEnv() returns { ...fileEnv, ...process.env, ...overrides }
- LLM config supports anthropic/openai/gemini/openrouter/minimax providers via AGENTMEMORY_LLM_PROVIDER and provider keys in .env

## Concepts
- environment configuration
- .env loading
- process.env hydration
- LLM provider config

## Files
- `~/MCP_Local/agentmemory/src/config.ts`

_Importance: 4 · Confidence: 1_
