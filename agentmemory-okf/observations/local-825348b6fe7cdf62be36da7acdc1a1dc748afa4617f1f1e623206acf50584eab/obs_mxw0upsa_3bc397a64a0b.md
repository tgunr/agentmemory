---
type: CommandRun
title: Tested Kilo API gateway auth behavior with valid, invalid, and missing keys
description: Diagnostic GET requests to api.kilo.ai/api/gateway endpoints /key, /credits, /models
resource: agentmemory://observation/obs_mxw0upsa_3bc397a64a0b
tags: ["API gateway authentication", "Kilo AI API", "HTTP 405 Method Not Allowed", "JWT token", "httpx client", "auth testing", "commandrun"]
timestamp: 2026-12-20T15:49:37.930548+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic script probing Kilo API gateway endpoints with valid, invalid, and absent credentials. /key and /credits return 405 regardless of auth, while /models returns 200 even with a bad or missing key, suggesting that endpoint does not require authentication. Findings may guide how the agent authenticates to the Kilo gateway.

## Facts
- API key length 311 characters, prefix "eyJhb…" indicating JWT-like format
- Tested GET requests to https://api.kilo.ai/api/gateway/key, /credits, and /models with good key, invalid key "kilo-bad-key-000", and no key
- /key and /credits returned HTTP 405 for all three key variants (good, bad, none)
- /models returned HTTP 200 for all three variants including no key, listing model "kilo-auto/efficient" (Auto Efficient)
- /models endpoint appears to be unauthenticated since it responds successfully without a valid API key
- Script run with empty PYTHONPATH using /Users/davec/Work/freefall/.venv/bin/python, exit code 0, cwd /Users/davec
- Heredoc script execution was flagged and auto-approved by an earlier user "always" approval setting

## Concepts
- API gateway authentication
- Kilo AI API
- HTTP 405 Method Not Allowed
- JWT token
- httpx client
- auth testing

_Importance: 4 · Confidence: 1_
