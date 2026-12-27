---
type: file_edit
title: Remove setsid wrapper from Hermes bootstrap launch
description: Patch applied to /tmp/hermes-try-start.sh
resource: agentmemory://observation/obs_muuq8o7p_59be73afaf54
tags: ["shell script patch", "setsid process detachment", "Hermes WebUI bootstrap", "file_edit"]
timestamp: 2026-10-05T04:05:40.114707+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A patch edit removed the `setsid` command wrapper from the Hermes WebUI bootstrap.py launch line in /private/tmp/hermes-try-start.sh. The script starts the web UI Python server in the background, redirects output to a log file, and captures the process ID. This changes process detachment behavior for the Hermes web UI startup.

## Facts
- Removed "setsid" from the line launching "$PY" /Users/davec/hermes-webui/bootstrap.py --no-browser
- File path: /private/tmp/hermes-try-start.sh (input referenced /tmp/hermes-try-start.sh)
- Patch succeeded; lint skipped for .sh files
- Environment variables set: HERMES_HOME=/Users/davec/.hermes, HERMES_WEBUI_HOST=0.0.0.0, HERMES_WEBUI_PORT=8787
- Script runs bootstrap.py in background with output redirected to $LOG and captures $PID

## Concepts
- shell script patch
- setsid process detachment
- Hermes WebUI bootstrap

## Files
- `/private/tmp/hermes-try-start.sh`

_Importance: 4 · Confidence: 1_
