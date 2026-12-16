---
type: CommandRun
title: Run nightly OKF indexing script
description: Executing nightly_okf_index.sh and inspecting nightly.log
resource: agentmemory://observation/obs_mxomvcb4_0774a89c6a10
tags: ["nightly indexing", "OKF (Open Knowledge Format)", "data consolidation", "bash scripting", "commandrun"]
timestamp: 2026-12-15T11:43:49.264904+00:00
source: agentmemory
session_id: local-9f9b2c5ac972d500efa5096c03a7fbd2741650dab66341bb900963ccdfa04ae5
importance: 4
confidence: 1
---
# Summary

The nightly OKF indexing script was executed successfully. The log output confirms processing of session data and document bundling without errors.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Exit code: 0 (success)
- Log summary: written=406, skipped=0, converted=433, empty=26, errors=0, total=459
- Indexing stats: indexed=8, skipped=2418, failed=0, total=2426
- Output directory: /Users/davec/data/consolidated-okf/incoming/abacus
- Bundle docs written: 432 to /Users/davec/data/consolidated-okf/bundle

## Concepts
- nightly indexing
- OKF (Open Knowledge Format)
- data consolidation
- bash scripting

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/consolidated-okf/nightly.log`
- `/Users/davec/data/consolidated-okf/bundle`

_Importance: 4 · Confidence: 1_
