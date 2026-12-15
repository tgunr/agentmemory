---
type: Error
title: Terminal command timeout
description: Execution of nightly OKF indexing script failed due to timeout
resource: agentmemory://observation/obs_mxn2i0ba_7ccac09446ad
tags: ["shell script timeout", "nightly indexing", "process timeout", "error"]
timestamp: 2026-12-14T09:25:48.694925+00:00
source: agentmemory
session_id: local-a6fdea4d157e8e4714780b9d5deae37369991bed0030e844c5694cb83befd216
importance: 5
confidence: 1
---
# Summary

An attempt to run the nightly OKF indexing script and inspect its log exceeded the allowed execution time. This prevents the completion of the indexing task and requires investigation into why the script is hanging or taking too long.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh; echo "---SCRIPT_EXIT:$?"; tail -n 15 /Users/davec/data/consolidated-okf/nightly.log
- Tool 'terminal' timed out after 420.0s
- The requested timeout in tool input was 600s, but the system enforcement triggered at 420s

## Concepts
- shell script timeout
- nightly indexing
- process timeout

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 5 · Confidence: 1_
