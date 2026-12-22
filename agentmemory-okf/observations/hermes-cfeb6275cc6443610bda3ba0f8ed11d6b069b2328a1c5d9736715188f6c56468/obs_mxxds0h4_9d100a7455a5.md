---
type: conversation
title: Gemini credit top-up link in AI Studio
description: AI Studio Prepay billing page fixes depleted prepayment credits and Live 1011/402 errors
resource: agentmemory://observation/obs_mxxds0h4_9d100a7455a5
tags: ["Gemini API billing", "Google AI Studio Prepay credits", "credit top-up", "HTTP 402/1011 errors", "Freefall Live mode", "brain.log", "conversation"]
timestamp: 2026-12-21T14:39:13Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 5
confidence: 1
---
# Summary

The user asked for a URL to add Gemini credits. The response identifies AI Studio billing as the correct place to top up Prepay credits, explains the $0 balance behind the depletion error, and warns that Cloud console purchases may not sync to AI Studio. Once credits are added, Freefall's Live mode should work again with the existing key.

## Facts
- Use https://aistudio.google.com/billing signed in with the same Google account that owns the Gemini key Freefall uses.
- The project is on the Prepay plan; the Credit balance card shows $0, matching the "prepayment credits are depleted" error.
- Click Buy credits; minimum is usually $5 (some regions/tiers ask $10). Credits are Gemini-API-only, expire after about 12 months, and are not refundable.
- Optional auto-reload can be enabled on the same page so a low balance tops itself up.
- https://aistudio.google.com/projects is the URL in the error; each project row has a Billing tier column showing Set up billing / Set up Prepay / No credits.
- https://ai.google.dev/gemini-api/docs/billing#buy-credits documents Prepay, Buy credits, and Auto-reload.
- Google AI Pro/Ultra subscribers can claim included monthly Gemini credits via Claim monthly credits in AI Studio left nav, but still need a Prepay balance of at least about $5 for them to be usable.
- Buying credit in Google Cloud console console.cloud.google.com → Billing often does not appear in the AI Studio Prepay wallet; AI Studio may show $0.00 while Cloud Billing shows funds.
- After the balance is positive, turn Live back on in Freefall; the saved Gemini key should work and brain.log should stop printing 1011 … prepayment credits are depleted.

## Concepts
- Gemini API billing
- Google AI Studio Prepay credits
- credit top-up
- HTTP 402/1011 errors
- Freefall Live mode
- brain.log

_Importance: 5 · Confidence: 1_
