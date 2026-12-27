---
type: CommandRun
title: Kilo gateway /responses endpoint auth and rate-limit probe
description: Tested kilo-auto/free and kilo-auto/balanced with and without bearer auth
resource: agentmemory://observation/obs_muct34fg_522a909ce7d3
tags: ["Kilo gateway", "OpenRouter upstream rate limit", "Responses API", "commandrun"]
timestamp: 2026-09-22T15:05:28.870636+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 4
confidence: 1
---
# Summary

A curl probe compared authenticated and unauthenticated calls to the Kilo /responses API. The free tier hit an upstream Poolside rate limit when authenticated, balanced succeeded but stopped at the token cap, and the no-auth free request completed successfully with a different provider model.

## Facts
- Authenticated kilo-auto/free request returned HTTP 429 with upstream rate limit from Poolside.
- Authenticated kilo-auto/balanced request returned HTTP 200 with model zai/glm-5.3-flash and incomplete status due to max_output_tokens.
- Unauthenticated kilo-auto/free request returned HTTP 200 with model nex-agi/nex-n2.5-pro:free and completed status.
- The balanced response included reasoning output but no final assistant message within 16 output tokens.

## Concepts
- Kilo gateway
- OpenRouter upstream rate limit
- Responses API

_Importance: 4 · Confidence: 1_
