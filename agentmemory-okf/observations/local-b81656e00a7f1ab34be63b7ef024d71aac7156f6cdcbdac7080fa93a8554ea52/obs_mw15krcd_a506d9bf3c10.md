---
type: CommandRun
title: Pytest execution failure
description: Running test suite for telegram-warden
resource: agentmemory://observation/obs_mw15krcd_a506d9bf3c10
tags: ["pytest failure", "assertion error", "dry run logging", "baiting engine", "IOC (Indicator of Compromise)", "commandrun"]
timestamp: 2026-11-03T20:41:17.672779+00:00
source: agentmemory
session_id: local-b81656e00a7f1ab34be63b7ef024d71aac7156f6cdcbdac7080fa93a8554ea52
importance: 6
confidence: 1
---
# Summary

The pytest suite was executed to validate engine behavior. Several tests related to baiting logic failed, specifically indicating that bait actions are not being correctly recorded as 'dry_run' turns in the store.

## Facts
- 3 tests failed: test_engine_baits_a_bot_and_harvests_indicators, test_engine_stops_baiting_at_the_budget, and test_engine_baits_are_logged_as_dry_runs_not_budget_spend
- test_engine_baits_are_logged_as_dry_runs_not_budget_spend failed with AssertionError: assert 0 >= 1 when checking dry_run counts
- The engine correctly identified an IOC (t.me/x_y_z_1 and an ETH address) but failed to log the bait action as a dry_run in the store

## Concepts
- pytest failure
- assertion error
- dry run logging
- baiting engine
- IOC (Indicator of Compromise)

## Files
- `tests/test_bait.py`
- `warden/engine/engine.py`
- `warden/store/store.py`

_Importance: 6 · Confidence: 1_
