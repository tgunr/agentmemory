---
type: Error
title: Nightly OKF Index Script Timeout
description: Execution of nightly_okf_index.sh failed due to timeout
resource: agentmemory://observation/obs_muaze6k4_f468b79ea468
tags: ["shell script timeout", "indexing process", "nightly_okf_index.sh", "error"]
timestamp: 2026-09-21T08:26:30.190980+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260921_031731
importance: 4
confidence: 1
---
# Summary

An attempt to run the nightly OKF indexing script failed because the process exceeded the 300-second execution limit. This indicates the indexing task is either too large for the current timeout configuration or is hanging.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Timeout occurred at 300.1s
- Configured timeout was 300.0s

## Concepts
- shell script timeout
- indexing process
- nightly_okf_index.sh

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
