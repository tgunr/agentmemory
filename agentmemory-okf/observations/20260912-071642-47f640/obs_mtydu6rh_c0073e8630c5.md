---
type: CommandRun
title: Fetched Kilo usage and subscription state
description: Ran ~/.hermes/scripts/kilo_usage.py to inspect credits and KiloPass
resource: agentmemory://observation/obs_mtydu6rh_c0073e8630c5
tags: ["Kilo API usage", "credit blocks", "KiloPass subscription", "auto top-up", "mUsd credits", "commandrun"]
timestamp: 2026-09-12T12:49:51.280842+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The command queried the Kilo API and returned the current credit block and KiloPass subscription state. The account has about $14.46 remaining from a $20.00 credit block, while the active tier_49 subscription has substantial current-period usage of $95.44 against $49.00 base credits plus a $19.60 bonus. The next billing and refill occurs on 2026-09-20.

## Facts
- Command ran from ~/.hermes using scripts/kilo_usage.py.
- Credit block balance is 14,455,398 mUsd against an amount of 20,000,000 mUsd.
- Auto top-up is enabled; total balance reported as 14,455,398 mUsd.
- Deductions include KiloClaw Hosting Standard enrollment of -4,000,000 mUsd plus other adjustments.
- KiloPass subscription is active on tier_49 monthly with an 8-month current streak.
- Next billing/refill is 2026-09-20T17:29:50Z with next bonus credits of $19.60.
- Current period has $49.00 base credits, $95.44 usage, $19.60 bonus credits, and $0 hosting cost.

## Concepts
- Kilo API usage
- credit blocks
- KiloPass subscription
- auto top-up
- mUsd credits

## Files
- `~/.hermes/scripts/kilo_usage.py`

_Importance: 4 · Confidence: 1_
