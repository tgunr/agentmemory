---
type: CommandRun
title: Fetch KiloCode usage and balance
description: Executing python script in ~/.hermes/scripts to check API credits
resource: agentmemory://observation/obs_mxnn6m9p_0e90a92f5485
tags: ["API usage monitoring", "billing and subscription", "mUsd (micro-USD)", "kilo_usage", "commandrun"]
timestamp: 2026-12-14T19:04:49.213237+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user executed a Python script to inspect KiloCode usage and balance via the KILOCODE_API_KEY. The output provides a detailed breakdown of credits, deductions, and the current active subscription status.

## Facts
- Current totalBalance_mUsd: 136038127 (approx. $136.04 USD)
- Subscription status: active, tier_19, monthly cadence via Stripe
- Balance details: balance_usd: 136.038127, pass_used: 132.35, pass_total: 26.6
- Recent deduction: KiloClaw Hosting - Standard: Enrollment (-4,000,000 mUsd)

## Concepts
- API usage monitoring
- billing and subscription
- mUsd (micro-USD)
- kilo_usage

## Files
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 3 · Confidence: 1_
