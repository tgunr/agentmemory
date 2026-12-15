---
type: CommandRun
title: API Key Validation Test
description: Testing multiple Kilo.ai API keys via python script
resource: agentmemory://observation/obs_mwurhhz0_9d6cfbfbb795
tags: ["API authentication", "HTTP 401 Unauthorized", "HTTP 403 Forbidden", "BYOK (Bring Your Own Key)", "token validation", "commandrun"]
timestamp: 2026-11-24T13:59:56.220467+00:00
source: agentmemory
session_id: local-1ac3a257f2001a5841856bf510bbc4117960fb57ebe3302769932e9d4577c51e
importance: 4
confidence: 1
---
# Summary

A Python one-liner was executed in the terminal to validate the status of several API keys against the Kilo.ai gateway. The results show that most keys are invalid and the one working key lacks permission for the requested model tier.

## Facts
- Keys 1, 2, and 3 returned HTTP 401 (INVALID_TOKEN)
- Key 4 returned HTTP 403 (BYOK error: model not available in subscription tier)
- The test targeted the https://api.kilo.ai/api/gateway/chat/completions endpoint
- The specific model being tested was kilo-auto/efficient

## Concepts
- API authentication
- HTTP 401 Unauthorized
- HTTP 403 Forbidden
- BYOK (Bring Your Own Key)
- token validation

_Importance: 4 · Confidence: 1_
