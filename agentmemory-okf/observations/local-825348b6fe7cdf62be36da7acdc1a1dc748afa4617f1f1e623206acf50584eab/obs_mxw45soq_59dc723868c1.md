---
type: CommandRun
title: OpenAI API key validation via keychain returned 401
description: Terminal command retrieved key from macOS keychain and tested against OpenAI models endpoint
resource: agentmemory://observation/obs_mxw45soq_59dc723868c1
tags: ["macOS keychain security find-generic-password", "OpenAI API authentication", "API key validation", "HTTP 401 Unauthorized", "commandrun"]
timestamp: 2026-12-20T17:22:13.754169+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command fetched the OPENAI_API_KEY from the macOS keychain (service ai.freefall.app) and validated it against the OpenAI /v1/models endpoint. The key exists and is 69 characters long, but the API returned HTTP 401, indicating the key is invalid or expired. No models were listed, suggesting authentication failure rather than a network issue.

## Facts
- Retrieved OPENAI_API_KEY from macOS keychain service "ai.freefall.app" using security find-generic-password
- Key length is 69 characters
- curl request to https://api.openai.com/v1/models returned HTTP 401 Unauthorized
- No realtime models found; total models count is 0
- Command duration was 14177ms, exit code 0
- Command was auto-approved via saved "always" approval after being flagged for script execution via -c flag

## Concepts
- macOS keychain security find-generic-password
- OpenAI API authentication
- API key validation
- HTTP 401 Unauthorized

_Importance: 5 · Confidence: 1_
