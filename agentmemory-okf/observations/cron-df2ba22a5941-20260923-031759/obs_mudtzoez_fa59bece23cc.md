---
type: Error
title: Terminal command failed due to invalid notify parameter
description: Running nightly OKF index script via bash
resource: agentmemory://observation/obs_mudtzoez_fa59bece23cc
tags: ["bash scripting", "command line argument types", "boolean vs string error", "error"]
timestamp: 2026-09-23T08:18:33.943802+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260923_031759
importance: 3
confidence: 1
---
# Summary

The attempt to run the nightly OKF index script failed because the 'notify' argument was passed as a string instead of a boolean. This prevented the shell command from executing.

## Facts
- Command attempted: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh 2&>1 | tail -n 200
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match).
- Input value for notify was the string "True" instead of the boolean true.

## Concepts
- bash scripting
- command line argument types
- boolean vs string error

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
