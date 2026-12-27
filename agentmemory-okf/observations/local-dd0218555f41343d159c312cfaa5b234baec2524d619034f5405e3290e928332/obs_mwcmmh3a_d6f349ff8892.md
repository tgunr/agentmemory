---
type: CommandRun
title: Kilo.ai gateway auth method comparison via terminal
description: Tested no auth, doubled Bearer, and x-api-key headers against chat/completions endpoint
resource: agentmemory://observation/obs_mwcmmh3a_d6f349ff8892
tags: ["API authentication", "x-api-key header", "Bearer token", "kilo.ai gateway", "macOS keychain security find-internet-password", "commandrun"]
timestamp: 2026-11-11T21:23:59.106458+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

Three authentication approaches were tested against the Kilo.ai gateway chat completions endpoint. Omitting auth and using a malformed doubled Bearer token both failed (503 and 401 respectively), while passing the keychain-retrieved token via the x-api-key header succeeded with HTTP 200, confirming x-api-key is the valid auth method for this gateway.

## Facts
- No auth header returned HTTP 503 with Nvidia provider error: content safety screening temporarily unavailable
- Authorization: Bearer Bearer $K (doubled Bearer prefix) returned HTTP 401 INVALID_TOKEN
- x-api-key: $K header returned HTTP 200 with successful chat completion from model nvidia/nemotron-3.5-super-vl:free, provider Nvidia
- Token $K was retrieved from macOS keychain service https://api.kilo.ai/api/gateway account Bearer via security find-internet-password
- Response bodies saved to /tmp/n.json, /tmp/d.json, /tmp/x.json respectively

## Concepts
- API authentication
- x-api-key header
- Bearer token
- kilo.ai gateway
- macOS keychain security find-internet-password

## Files
- `/tmp/n.json`
- `/tmp/d.json`
- `/tmp/x.json`

_Importance: 5 · Confidence: 1_
