---
type: Search
title: Search skills for Kilo auto models
description: Searching /Users/davec/.hermes/skills for kilo-auto patterns
resource: agentmemory://observation/obs_mto2mu9j_13a504733ce8
tags: ["Kilo Gateway", "kilo-auto models", "API troubleshooting", "OpenAI completion format", "search"]
timestamp: 2026-09-05T07:38:30.963360+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 3
confidence: 1
---
# Summary

The search identified several skill files containing configuration and troubleshooting details for Kilo Gateway and Kilo auto models. It specifically highlights the correct API endpoints for BTT and troubleshooting steps for model authorization issues.

## Facts
- Kilo Gateway base URL: https://api.kilo.ai/api/gateway
- Kilo models include kilo-auto/free, kilo-auto/small, kilo-auto/balanced, and kilo-auto/frontier
- Kilo API key environment variable: KILOCODE_API_KEY
- BetterTouchTool (BTT) requires the full endpoint URL: https://api.kilo.ai/api/gateway/v1/chat/completions
- Error PAID_MODEL_AUTH_REQUIRED indicates a need for Kilo account authorization/credits

## Concepts
- Kilo Gateway
- kilo-auto models
- API troubleshooting
- OpenAI completion format

## Files
- `/Users/davec/.hermes/skills/mcp/mcp-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/skills/apple/bettertouchtool/SKILL.md`

_Importance: 3 · Confidence: 1_
