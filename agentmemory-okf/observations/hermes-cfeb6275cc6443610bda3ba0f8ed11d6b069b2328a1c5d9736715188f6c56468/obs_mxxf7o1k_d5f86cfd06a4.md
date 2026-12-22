---
type: conversation
title: Gemini $20 credit verified working; UI balance display issue
description: Support reply diagnosing why prepaid credit is missing from the console
resource: agentmemory://observation/obs_mxxf7o1k_d5f86cfd06a4
tags: ["Gemini API prepay credits", "Google AI Studio billing", "WebSocket Live API", "prepayment credits depleted error", "402 payment required", "conversation"]
timestamp: 2026-12-21T15:19:23Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 4
confidence: 1
---
# Summary

The user reported a $20 credit that was not showing up. The assistant verified the credit is actually active by probing the Gemini API with the stored key, confirming live billing works, and explained that the console display likely reflects a different wallet or account.

## Facts
- The $20 credit is on the API key and active; the UI simply is not displaying it.
- Direct probes with the GEMINI_API_KEY stored in Freefall's Keychain (ai.freefall.app) returned GET /v1beta/models → 200.
- Live WebSocket connections to gemini-live-1 and gemini-4-live both returned setupComplete OK.
- A live turn responding "Reply with the single word: ready" completed and was billed (117 tokens in usageMetadata) with no 402 and no 1011 prepayment credits depleted error.
- Advice: press Live in the popover; if it disconnects again, check ~/Library/Logs/Freefall/brain.log.
- Possible causes listed: wrong balance location (AI Studio billing at aistudio.google.com/billing vs Cloud console billing), wrong Google account, payment still pending, or the Cloud Billing account remaining "Closed" after a prepay deposit works.
- Suggested paper trail: AI Studio Billing → Transactions tab; also check https://pay.google.com → Subscriptions & services → Cloud Prepay.

## Concepts
- Gemini API prepay credits
- Google AI Studio billing
- WebSocket Live API
- prepayment credits depleted error
- 402 payment required

## Files
- `~/Library/Logs/Freefall/brain.log`

_Importance: 4 · Confidence: 1_
