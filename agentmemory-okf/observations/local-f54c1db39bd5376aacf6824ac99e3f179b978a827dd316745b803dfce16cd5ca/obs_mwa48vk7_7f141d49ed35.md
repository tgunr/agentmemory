---
type: CommandRun
title: Probe Kilo gateway endpoints
description: Test completions vs chat completions availability
resource: agentmemory://observation/obs_mwa48vk7_7f141d49ed35
tags: ["API endpoint compatibility", "Kilo gateway", "chat completions", "commandrun"]
timestamp: 2026-11-10T03:13:59.235243+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The command tested whether the older completions endpoint is available. It is not; the gateway only supports chat completions, responses, and messages. Chat completions works and returned a successful model response.

## Facts
- GET/POST to https://api.kilo.ai/api/gateway/v1/completions returned HTTP 400 with error "Invalid path".
- The gateway message states it only accepts `/chat/completions`, `/responses`, and `/messages`.
- POST to https://api.kilo.ai/api/gateway/v1/chat/completions returned HTTP 200.
- The chat completions response used model `deepseek/deepseek-v4.1-flash-1017` and returned content "Hi! 👋 What's up?".

## Concepts
- API endpoint compatibility
- Kilo gateway
- chat completions

## Files
- `/tmp/fim.json`
- `/tmp/chat.json`

_Importance: 5 · Confidence: 1_
