---
type: CommandRun
title: Inspect cli.py provider mappings and dispatch.py snippet
description: Read selected sections of Freefall CLI and dispatch code
resource: agentmemory://observation/obs_mxw0u08d_67d5d4e49ae3
tags: ["provider vendor mapping", "API key environment variables", "Freefall app keychain integration", "CLI dispatch", "commandrun"]
timestamp: 2026-12-20T15:49:04.813418+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

The command inspected provider and key-handling code in cli.py plus a dispatch.py section. It confirms the CLI's vendor-to-env-var and app-provider mappings and its key-status reporting behavior, while the dispatch snippet was only partially visible due to truncation.

## Facts
- The terminal command completed successfully with no error.
- cli.py defines DEFAULT_PING_MODELS for openai, anthropic, gemini, openrouter, and deepseek.
- KEY_ENV_FOR maps vendors to environment variable names such as OPENAI_API_KEY and ANTHROPIC_API_KEY.
- APP_ID is "ai.freefall.app" and APP_PROVIDERS maps app brain vendor names to internal vendors.
- cli.py reports provider key status using env var names only, never values.
- The dispatch.py lines 210-240 request output was truncated; visible tail includes a "Switch to Dry-ru..." string.

## Concepts
- provider vendor mapping
- API key environment variables
- Freefall app keychain integration
- CLI dispatch

## Files
- `src/freefall/cli.py`
- `src/freefall/server/dispatch.py`

_Importance: 4 · Confidence: 1_
