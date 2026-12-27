---
type: CommandRun
title: Inspect agentmemory .env for LLM and provider settings
description: Checked active and commented environment variables in ~/.agentmemory/.env
resource: agentmemory://observation/obs_mwupxohi_acf1ee2b6fd3
tags: ["agentmemory configuration", "environment variables", "local LLM provider", "OpenAI-compatible API", "commandrun"]
timestamp: 2026-11-24T13:16:31.926147+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The grep inspected the agentmemory environment file and showed the active configuration uses a local OpenAI-compatible endpoint at 127.0.0.1:11434 with qwen3:14b, while Kilo settings remain commented. Memory compression, context injection, reflection, all tools, and stale index dropping are enabled.

## Facts
- Active OPENAI_BASE_URL=http://127.0.0.1:11434/v1
- Active OPENAI_MODEL=qwen3:14b
- Active AGENTMEMORY_LLM_PROVIDER=openai
- Active AGENTMEMORY_LLM_TIMEOUT_MS=120000
- Active AGENTMEMORY_AUTO_COMPRESS=true
- Active AGENTMEMORY_INJECT_CONTEXT=true
- Active AGENTMEMORY_REFLECT=true
- Active AGENTMEMORY_TOOLS=all
- Active AGENTMEMORY_SLOTS=true
- Active AGENTMEMORY_DROP_STALE_INDEX=true
- Active AGENTMEMORY_DATA_DIR=/Users/davec/data/agentmemory
- Kilo gateway/model settings are commented out
- AGENTMEMORY_SECRET is configured; value redacted

## Concepts
- agentmemory configuration
- environment variables
- local LLM provider
- OpenAI-compatible API

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
