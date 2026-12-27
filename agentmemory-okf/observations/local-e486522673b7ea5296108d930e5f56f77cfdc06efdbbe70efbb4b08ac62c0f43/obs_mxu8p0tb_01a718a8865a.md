---
type: CommandRun
title: Nightly OKF index script execution
description: Ran ~/.hermes/scripts/nightly_okf_index.sh with HERMES_OKF_NO_INDEX=1
resource: agentmemory://observation/obs_mxu8p0tb_01a718a8865a
tags: ["nightly batch indexing", "idempotent processing", "HERMES_OKF_NO_INDEX environment variable", "commandrun"]
timestamp: 2026-12-19T09:53:36.863419+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

The nightly OKF index script executed successfully via terminal with exit code 0. Indexing was skipped due to the HERMES_OKF_NO_INDEX=1 environment variable; all 9998 distillable sessions out of 10660 were already processed idempotently, resulting in 0 new bundle docs written and 0 no-content sessions.

## Facts
- Command completed with exit code 0 (rc=0)
- Indexing skipped because HERMES_OKF_NO_INDEX=1 was set
- Total sessions: 10660 | distillable: 9998
- Written: 0 | skipped (idempotent): 9998 | no-content: 0
- Notes directory: /home/davec/.startup/basic-memory/summary/agentmemory

## Concepts
- nightly batch indexing
- idempotent processing
- HERMES_OKF_NO_INDEX environment variable

## Files
- `~/.hermes/scripts/nightly_okf_index.sh`
- `/home/davec/data/okf/nightly.log`
- `/home/davec/.startup/basic-memory/summary/agentmemory`
- `/home/davec/data/okf/incoming/abacus`
- `/home/davec/data/okf/bundle`

_Importance: 4 · Confidence: 1_
