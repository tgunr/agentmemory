---
type: Search
title: Web search for ICE-THIN epoxy pricing failed
description: Attempted to look up ICE-THIN flood coat epoxy price for a 1 gallon kit.
resource: agentmemory://observation/obs_mtday66r_28a6ff95e9ef
tags: ["web search", "rate limiting", "MCP response", "Exa API", "hermes tools", "search"]
timestamp: 2026-08-28T18:45:48.624953+00:00
source: agentmemory
session_id: 20260828_133859_fce7d4
importance: 3
confidence: 1
---
# Summary

The web search for ICE-THIN flood coat epoxy pricing failed because Brave Search was rate-limited. A fallback Keyless Exa search also failed with an unexpected MCP response shape. No pricing information was retrieved.

## Facts
- Query was: ICE-THIN flood coat epoxy price 1 gallon kit.
- Brave Search returned HTTP 429.
- Keyless rescue also failed: Keyless Exa search returned "Unrecognized MCP response shape."
- Suggested remedy is to set EXA_API_KEY or another web backend via hermes tools for reliable service.

## Concepts
- web search
- rate limiting
- MCP response
- Exa API
- hermes tools

_Importance: 3 · Confidence: 1_
