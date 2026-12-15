---
type: CommandRun
title: Hermes cron and gateway status check
description: Diagnostics of cron jobs and gateway service state
resource: agentmemory://observation/obs_mxom15n4_439c4fd1c6c6
tags: ["cron job failure", "RuntimeStoreError", "GatewayRPCError", "module version mismatch", "hermes update", "commandrun"]
timestamp: 2026-12-15T11:20:20.944751+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The user ran diagnostics on the Hermes system, revealing that the gateway services are out of sync with the current code version due to an incomplete update. Additionally, multiple cron jobs are failing with runtime parameter errors, likely stemming from the version mismatch or recent code changes.

## Facts
- A previous `hermes update` left gateways running pre-update modules (mixed sys.modules).
- Four cron jobs are reporting `RuntimeStoreError: invalid_params`.
- Affected jobs: agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, and Evening wind-down.
- The "Evening wind-down" job has failed twice in a row.
- Historical errors include `GatewayRPCError: invalid_params` and `ImportError` regarding `authority_persistence`.

## Concepts
- cron job failure
- RuntimeStoreError
- GatewayRPCError
- module version mismatch
- hermes update

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`
- `/Users/davec/.hermes/scripts/sync-shared-skills.sh`

_Importance: 6 · Confidence: 1_
