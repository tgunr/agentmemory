---
type: CommandRun
title: Listed Kilo AI kilo-auto models and pricing via API
description: Terminal command authenticated with KILO_API_KEY from /home/davec/.hermes/.env
resource: agentmemory://observation/obs_mxugrbra_d4fb321a19b0
tags: ["API key authentication", "REST API model listing", "shell command execution", "kilo-auto model pricing", "commandrun"]
timestamp: 2026-12-19T13:39:21.286183+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command fetched the Kilo AI model list using a bearer token from a local .env file, then filtered and printed model IDs with pricing for kilo-auto/ prefixed models. The result shows most models are free or unpriced (-1), while kilo-auto/small carries per-token pricing. This matters as it surfaces available model options and cost structure for the kilo-auto family.

## Facts
- Tool: terminal, duration_ms: 665, exit_code: 0, is_error: false
- Command read KILO_API_KEY from /home/davec/.hermes/.env and called https://api.kilo.ai/api/gateway/v1/models
- Five kilo-auto models returned: efficient, free, frontier, balanced, small
- Only kilo-auto/small has non-zero pricing: prompt 0.00000005, completion 0.0000004, input_cache_read 0.000000005
- Other models show pricing 0 or -1 across prompt, completion, request, image, web_search, internal_reasoning
- Command was flagged for script execution via -c flag and auto-approved by a saved 'always' approval

## Concepts
- API key authentication
- REST API model listing
- shell command execution
- kilo-auto model pricing

## Files
- `/home/davec/.hermes/.env`

_Importance: 5 · Confidence: 1_
