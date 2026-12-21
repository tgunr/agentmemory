---
type: CommandRun
title: Nightly OKF index script timed out due to foreground limit
description: post_tool_call hook attempted a 900s foreground command exceeding the 600s maximum
resource: agentmemory://observation/obs_mtj5yerf_5b3a457e9a16
tags: ["foreground timeout limit", "background=true with notify_on_complete=true", "nightly index script", "commandrun"]
timestamp: 2026-09-01T21:12:38.709970+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

The agent tried to run the nightly OKF index script with a 900-second foreground timeout, but the system enforces a 600-second maximum for foreground commands. The command did not execute and returned a timeout configuration error instead, advising the use of background execution with notification on completion for long-running tasks.

## Facts
- Command attempted: bash ~/.hermes/scripts/nightly_okf_index.sh 2&>1; echo "SCRIPT_EXIT=$?"; echo "--- last log lines ---"; tail -6 ~/data/consolidated-okf/nightly.log
- Requested timeout: 900 seconds
- Maximum allowed foreground timeout: 600 seconds
- Error returned: Foreground timeout 900s exceeds the maximum of 600s. Use background=true with notify_on_complete=true for long-running commands.
- Target script: ~/.hermes/scripts/nightly_okf_index.sh
- Log file referenced: ~/data/consolidated-okf/nightly.log

## Concepts
- foreground timeout limit
- background=true with notify_on_complete=true
- nightly index script

## Files
- `~/.hermes/scripts/nightly_okf_index.sh`
- `~/data/consolidated-okf/nightly.log`

_Importance: 5 · Confidence: 1_
