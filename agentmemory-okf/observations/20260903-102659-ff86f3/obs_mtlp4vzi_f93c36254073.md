---
type: CommandRun
title: Kilo API balance/credits/me probe fails; .env sourcing errors
description: curl to api.kilo.ai endpoints with sourced API key
resource: agentmemory://observation/obs_mtlp4vzi_f93c36254073
tags: ["API authentication", "Bearer token", "环境变量加载错误", "dotenv sourcing", "curl probing endpoints", "Kilo Code API", "commandrun"]
timestamp: 2026-09-03T15:45:06.024741+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 5
confidence: 1
---
# Summary

Attempting to query Kilo (Kilo Code) API billing/account endpoints via curl while sourcing ~/.hermes/.env revealed two malformed lines in the env file and that the /api/credits path is not an API endpoint — it serves the app's HTML frontend instead. The balance endpoint returned nothing, so no account data was obtained, and the .env file needs fixing (quoting) before reliable use.

## Facts
- Sourcing ~/.hermes/.env produced errors: line 483 "Chrome.app/Contents/MacOS/Google: No such file or directory" (unquoted path value) and line 505 "cfat_...: command not found" (unquoted value interpreted as command)
- The /api/gateway/balance endpoint returned empty output
- The /api/credits endpoint returned a full HTML page (Next.js/Vercel app.kilo.ai site, title "Kilo Code - Open source AI agent VS Code extension"), not JSON
- Output was truncated before the ---me--- endpoint result
- Uses Bearer token via $KILOCODE_API_KEY header

## Concepts
- API authentication
- Bearer token
- 环境变量加载错误
- dotenv sourcing
- curl probing endpoints
- Kilo Code API

## Files
- `~/.hermes/.env`

_Importance: 5 · Confidence: 1_
