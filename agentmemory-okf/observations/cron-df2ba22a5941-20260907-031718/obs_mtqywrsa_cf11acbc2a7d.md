---
type: Error
title: Command execution failed due to timeout
description: Attempted to run nightly index script via bash
resource: agentmemory://observation/obs_mtqywrsa_cf11acbc2a7d
tags: ["command timeout", "background execution", "nightly index", "error"]
timestamp: 2026-09-07T08:17:34.377015+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260907_031718
importance: 3
confidence: 1
---
# Summary

The attempt to run a long-running nightly indexing script failed because the requested timeout exceeds the system's foreground limit. To execute this successfully, the command must be run in the background with notification enabled.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Requested timeout: 1800s
- Maximum foreground timeout allowed: 600s

## Concepts
- command timeout
- background execution
- nightly index

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
