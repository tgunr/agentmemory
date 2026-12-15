---
type: Search
title: Search for Kilo AI billing and usage endpoints
description: Investigating api.kilo.ai credit and balance endpoints
resource: agentmemory://observation/obs_mtlp2t9r_20e6e7a14b2f
tags: ["API endpoint discovery", "usage and billing", "402 Payment Required", "search"]
timestamp: 2026-09-03T15:43:29.195422+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

The search was conducted to identify specific API endpoints for monitoring credits, balance, or usage on api.kilo.ai. Results suggest that billing issues trigger 402 errors and point towards usage-and-billing documentation within the Kilo-Org repository.

## Facts
- Kilo Gateway error response for insufficient balance (code 402) includes a "buyCreditsUrl" pointing to https://app.kilo.ai/credits
- OpenClaw documentation mentions querying https://api.kilo.ai/api/gateway/models at startup
- A specific documentation file exists at packages/kilo-docs/pages/gateway/usage-and-billing.md in the Kilo-Org/kilocode repository

## Concepts
- API endpoint discovery
- usage and billing
- 402 Payment Required

## Files
- `packages/kilo-docs/pages/gateway/usage-and-billing.md`

_Importance: 4 · Confidence: 1_
