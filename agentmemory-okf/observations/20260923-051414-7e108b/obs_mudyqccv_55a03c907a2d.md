---
type: CommandRun
title: Search for BYOK and API key instructions
description: Searching documentation for API key configuration patterns
resource: agentmemory://observation/obs_mudyqccv_55a03c907a2d
tags: ["BYOK (Bring Your Own Key)", "API key configuration", "Environment variables", "kilo.json", "OpenAI-compatible endpoint", "commandrun"]
timestamp: 2026-09-23T10:31:16.493581+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

The user searched the documentation for "Bring Your Own Key" (BYOK) and API key management patterns. This revealed the primary methods for model authentication: UI settings, environment variables, and the `kilo.json` configuration file.

## Facts
- API keys can be configured via Settings > Providers in the UI.
- API keys can be set as environment variables.
- API keys can be configured in the `kilo.json` config file.
- Specific providers mentioned: Alibaba Cloud (DashScope), Anthropic (Claude), AWS Bedrock, Cerebras, Chutes AI, and Anaconda Desktop (local).
- Anaconda Desktop uses an OpenAI-compatible endpoint and can be refreshed via `/connect`.

## Concepts
- BYOK (Bring Your Own Key)
- API key configuration
- Environment variables
- kilo.json
- OpenAI-compatible endpoint

## Files
- `/tmp/kilo_llms.txt`

_Importance: 4 · Confidence: 1_
