---
type: file_write
title: Wrote Kilo gateway probe script
description: Scratch script to list model ids and test a chat completion
resource: agentmemory://observation/obs_mxw0ssvj_daba1609fcc0
tags: ["Kilo gateway", "OpenAI-compatible API", "httpx", "model probe", "file_write"]
timestamp: 2026-12-20T15:48:08.623034+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A scratch probe script was created to inspect the Kilo gateway's available model ids and verify a streaming chat completion against kilo-auto/efficient. It reads credentials from environment variables and prints model metadata plus the raw response body for diagnosis.

## Facts
- Wrote /Users/davec/.hermes/profiles/develop/cache/scratch/kilo_probe.py (1696 bytes, verified, lint ok)
- Uses httpx against BASE from KILO_BASE env (default https://api.kilo.ai/api/gateway) with Bearer token from KILO_API_KEY
- GET /models prints count, kilo-auto-prefixed ids, sample, and first entry; POST /chat/completions uses model kilo-auto/efficient with prompt "Reply with the single word: ready", max_tokens 40, stream True, include_usage, temperature 0.2

## Concepts
- Kilo gateway
- OpenAI-compatible API
- httpx
- model probe

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/kilo_probe.py`

_Importance: 3 · Confidence: 1_
