---
type: Error
title: Terminal command execution failed
description: Incorrect parameter type for notify in terminal tool call
resource: agentmemory://observation/obs_mu0z1sqj_d57464fd9e4e
tags: ["boolean type error", "command execution", "error"]
timestamp: 2026-09-14T08:19:10.649329+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260914_031721
importance: 3
confidence: 1
---
# Summary

The attempt to run the nightly OKF index script failed because the 'notify' parameter was passed as a string 'True' instead of a boolean true. This prevented the command from executing.

## Facts
- Command attempted: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Error message: notify must be true/false or a list of strings
- Input provided: "notify": "True" (string instead of boolean)

## Concepts
- boolean type error
- command execution

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`
- `/tmp/nightly_okf_index.out`

_Importance: 3 · Confidence: 1_
