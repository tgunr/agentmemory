---
type: Error
title: Himalaya envelope listing timed out after 30s
description: Cron task terminal call exited with code 124
resource: agentmemory://observation/obs_mxoe3zhj_f40820bfcdf4
tags: ["Himalaya CLI", "email envelope listing", "terminal command timeout", "exit code 124", "PIPESTATUS", "cron job", "error"]
timestamp: 2026-12-15T07:38:36.007386+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 5
confidence: 1
---
# Summary

The scheduled cron terminal call attempted to list the latest five email envelopes in JSON format from the default Himalaya account, but it hung and was terminated after the 30-second timeout. Because the pipeline never reached the status echo, the exact failing stage is not confirmed; increasing the timeout or isolating the Himalaya invocation is needed to diagnose it.

## Facts
- Command run: himalaya envelope list --account default -s 5 --json 2>&1 | head -c 3000; echo; echo PIPE_RC=${PIPESTATUS[0]}
- Tool: terminal; timeout configured to 30 seconds; duration 30427 ms.
- Output: "[Command timed out after 30s]" with exit_code 124 and is_error true.
- The timeout occurred before the pipeline printed PIPE_RC, so it is unknown whether Himalaya or the pipeline stalled.
- Task ID: cron:4146a8cc1cca:9b932af4b0ae4afca820aff7af5a0b0b
- Suggested remediation from tool hint: raise timeout up to 600s foreground or run in background with notify_on_complete=true.

## Concepts
- Himalaya CLI
- email envelope listing
- terminal command timeout
- exit code 124
- PIPESTATUS
- cron job

_Importance: 5 · Confidence: 1_
