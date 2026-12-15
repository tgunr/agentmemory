---
type: CommandRun
title: Investigate failing cron jobs
description: Analyzing error logs for specific Hermes cron jobs
resource: agentmemory://observation/obs_mxolz16d_fb526e905096
tags: ["RuntimeStoreError", "cron job monitoring", "invalid_params", "model provider integration", "commandrun"]
timestamp: 2026-12-15T11:18:41.845908+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

The user ran a diagnostic script to inspect the status and recent logs of three specific Hermes cron jobs. All three jobs are currently in an error state due to a 'RuntimeStoreError: invalid_params', indicating a possible issue with the model parameters or the provider interface.

## Facts
- Three cron jobs (9dfd463ca7d0, 4b310d35c4fd, df2ba22a5941) are failing with 'RuntimeStoreError: invalid_params'
- Jobs include: agentmemory-okf-mirror, hermes-conversations-okf-mirror, and nightly-okf-index
- The failing jobs use model 'kilo-auto/free' via provider 'kilocode'
- The errors occur consistently across multiple jobs, suggesting a shared configuration or provider issue

## Concepts
- RuntimeStoreError
- cron job monitoring
- invalid_params
- model provider integration

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/output/9dfd463ca7d0/2026-12-15_05-15-30.md`
- `~/.hermes/cron/output/4b310d35c4fd/2026-12-15_03-00-36.md`
- `~/data/consolidated-okf/nightly.log`

_Importance: 6 · Confidence: 1_
