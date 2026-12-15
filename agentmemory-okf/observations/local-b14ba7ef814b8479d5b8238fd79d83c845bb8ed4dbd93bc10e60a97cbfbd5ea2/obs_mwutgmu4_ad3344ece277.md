---
type: CommandRun
title: Check worker status and environment variables
description: Verifying REST worker and iii processes and agentmemory configuration
resource: agentmemory://observation/obs_mwutgmu4_ad3344ece277
tags: ["process monitoring", "environment variables", "LLM provider configuration", "agentmemory", "commandrun"]
timestamp: 2026-11-24T14:55:15.100040+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

The command checked the operational status of the REST worker and iii processes while inspecting the agentmemory environment configuration. Both services are running, and the LLM provider is configured to use a custom Kilo AI gateway.

## Facts
- REST worker (dist/index.mjs) is UP
- iii process is UP
- OPENAI_BASE_URL is set to https://api.kilo.ai/api/gateway/v1
- OPENAI_MODEL is set to kilo-auto/small
- AGENTMEMORY_AUTO_COMPRESS is enabled (true)
- AGENTMEMORY_LLM_PROVIDER is set to openai

## Concepts
- process monitoring
- environment variables
- LLM provider configuration
- agentmemory

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
