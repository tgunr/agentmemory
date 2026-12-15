---
type: WebFetch
title: Fetch Kilo AI Gateway Usage and Billing Docs
description: Retrieving documentation regarding cost tracking and organization controls
resource: agentmemory://observation/obs_mtlp3ds8_4e6ae4178d88
tags: ["microdollar precision billing", "organization spending controls", "model allow lists", "BYOK (Bring Your Own Key)", "HTTP 402 Insufficient Balance", "usage tracking", "webfetch"]
timestamp: 2026-09-03T15:43:55.781279+00:00
source: agentmemory
session_id: 20260903_102659_ff86f3
importance: 4
confidence: 1
---
# Summary

The user fetched the Kilo AI Gateway usage and billing documentation via curl. This provides essential context on how the system handles microdollar billing, organization-level spending controls, and model authorization via allow lists.

## Facts
- Kilo tracks costs with microdollar precision (1 USD = 1,000,000 microdollars).
- Billing flow: Balance check -> Request execution -> Usage tracking -> Atomic balance update.
- Insufficient balance returns HTTP 402 error.
- Organizations support shared balances, per-user daily limits, auto top-up, and minimum balance alerts.
- Organization controls include model allow lists (with wildcard support), provider allow lists, data collection policies, and spending limits.
- Free models tagged with :free have zero cost; BYOK (Bring Your Own Key) requests have $0 cost on Kilo's side.

## Concepts
- microdollar precision billing
- organization spending controls
- model allow lists
- BYOK (Bring Your Own Key)
- HTTP 402 Insufficient Balance
- usage tracking

## Files
- `/tmp/kilo-usage-billing.md`

_Importance: 4 · Confidence: 1_
