---
type: file_write
title: SSH logging wrapper script created
description: /tmp/ssh-wrap.sh resolved to /private/tmp/ssh-wrap.sh
resource: agentmemory://observation/obs_mtdau1bp_a59e2231f9d3
tags: ["bash script", "SSH wrapper", "stderr tee logging", "process debugging", "file_write"]
timestamp: 2026-08-28T18:42:35.697472+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A bash SSH logging wrapper was written to capture ssh invocations spawned by the Hermes application. The script records command arguments, environment PATH, working directory, and stderr output to /tmp/ssh-wrap.log before forwarding execution to /usr/bin/ssh and preserving its exit code. This provides observability into SSH-based operations within the app.

## Facts
- Wrote 320-byte bash script to /private/tmp/ssh-wrap.sh
- Script wraps /usr/bin/ssh to log invocations from the Hermes app
- Logs timestamp, argv, PATH, PWD, and stderr to /tmp/ssh-wrap.log
- Delegates to real ssh with stderr tee'd to both log and original stderr
- Preserves exit code via exit $?

## Concepts
- bash script
- SSH wrapper
- stderr tee logging
- process debugging

## Files
- `/private/tmp/ssh-wrap.sh`

_Importance: 5 · Confidence: 1_
