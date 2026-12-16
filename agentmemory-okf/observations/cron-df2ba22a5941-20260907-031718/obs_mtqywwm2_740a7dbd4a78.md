---
type: Error
title: Terminal command execution failed
description: Attempted to run nightly indexing script with invalid notification parameter
resource: agentmemory://observation/obs_mtqywwm2_740a7dbd4a78
tags: ["command line arguments", "boolean type error", "shell scripting", "error"]
timestamp: 2026-09-07T08:17:40.629527+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260907_031718
importance: 2
confidence: 1
---
# Summary

The attempt to run the nightly OKF indexing script failed because the 'notify' argument was passed as a string "True" instead of a boolean true. This prevented the script from executing via the terminal tool.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Error: notify must be true/false or a list of strings
- Provided notify value was "True" (string instead of boolean)

## Concepts
- command line arguments
- boolean type error
- shell scripting

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 2 · Confidence: 1_
