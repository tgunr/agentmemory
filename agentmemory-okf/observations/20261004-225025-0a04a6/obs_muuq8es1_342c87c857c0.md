---
type: file_write
title: Write diagnostic webui startup script
description: Shell script to test Python interpreter for Hermes webui on port 8787
resource: agentmemory://observation/obs_muuq8es1_342c87c857c0
tags: ["shell script", "process management", "environment isolation", "health check polling", "hermes webui", "file_write"]
timestamp: 2026-10-05T04:05:27.886810+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic bash script was written to test whether a candidate Python interpreter can launch the Hermes webui bootstrap on port 8787 under a clean, launchd-identical environment. It starts the process with setsid, polls the /health endpoint for up to 25 seconds, and guarantees process cleanup via an EXIT trap that terminates the process group.

## Facts
- Script written to /tmp/hermes-try-start.sh, resolved to /private/tmp/hermes-try-start.sh
- 1540 bytes written; dirs created; lint skipped for .sh files
- Accepts python path ($1) and label ($2) as arguments
- Launches bootstrap.py with setsid under env -i with minimal launchd-like environment
- Sets HERMES_WEBUI_PORT=8787 and polls http://127.0.0.1:8787/health for up to 25 seconds
- Uses EXIT trap to kill process group and never leaves a process behind

## Concepts
- shell script
- process management
- environment isolation
- health check polling
- hermes webui

## Files
- `/tmp/hermes-try-start.sh`
- `/private/tmp/hermes-try-start.sh`

_Importance: 5 · Confidence: 1_
