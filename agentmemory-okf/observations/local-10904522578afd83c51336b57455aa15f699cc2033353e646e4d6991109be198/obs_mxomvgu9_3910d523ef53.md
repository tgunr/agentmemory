---
type: CommandRun
title: Verify nightly OKF consolidation job
description: Checking hermes cron job status and nightly log output
resource: agentmemory://observation/obs_mxomvgu9_3910d523ef53
tags: ["cron job monitoring", "data consolidation", "nightly-okf-index", "RuntimeStoreError", "commandrun"]
timestamp: 2026-12-15T11:43:55.137720+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 4
confidence: 1
---
# Summary

The user ran a complex terminal command to inspect the hermes cron job history and the latest markdown report. The investigation confirms that while a recent run failed due to invalid parameters, the latest execution was successful with zero failures.

## Facts
- Job ID df2ba22a5941 (nightly-okf-index) succeeded on 2026-12-15.
- Consolidation results: indexed 8, skipped 2418, failed 0, total 2426.
- A previous run (2026-12-15T03:17:30) failed with RuntimeStoreError: invalid_params.
- The latest consolidation output was written to /Users/davec/data/consolidated-okf/incoming/abacus.

## Concepts
- cron job monitoring
- data consolidation
- nightly-okf-index
- RuntimeStoreError

## Files
- `/Users/davec/.hermes/cron/output/df2ba22a5941/2026-12-15_05-43-53.md`
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 4 · Confidence: 1_
