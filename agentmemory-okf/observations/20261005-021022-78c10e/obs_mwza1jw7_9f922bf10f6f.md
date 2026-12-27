---
type: Error
title: Terminal command rejected due to background '&' operator
description: Attempt to start imgtagplus server and test API endpoint
resource: agentmemory://observation/obs_mwza1jw7_9f922bf10f6f
tags: ["terminal command backgrounding", "server startup and health check", "imgtagplus API", "error"]
timestamp: 2026-11-27T17:50:29.623449+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

A terminal command intended to restart the imgtagplus server and verify its API endpoint was rejected because it used the '&' backgrounding operator inline. The system requires background jobs to be submitted via terminal(..., background=true) with notify_on_complete=true, followed by separate health-check calls. No server was started and no API test was performed.

## Facts
- Tool: terminal; attempted to kill existing server.py, start imgtagplus/server.py with IMGTAGPLUS_DEFAULT_DIR=/Users/davec/Desktop/DXF/Samples, curl http://127.0.0.1:5002/api/images?path=/Users/davec/Desktop/DXF/Samples, and inspect /tmp/server_stderr.log
- Error: Foreground command uses '&' backgrounding; must re-send without '&' using terminal(..., background=true) with notify_on_complete=true
- Workdir: /Users/davec/Desktop/DXF/imgtagplus; exit_code: -1; duration: 89ms; task_id: 20261005_021022_78c10e

## Concepts
- terminal command backgrounding
- server startup and health check
- imgtagplus API

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`
- `/tmp/server_stderr.log`

_Importance: 4 · Confidence: 1_
