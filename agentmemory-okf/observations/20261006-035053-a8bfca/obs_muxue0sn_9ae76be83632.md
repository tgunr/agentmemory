---
type: Error
title: Background server launch rejected by terminal policy
description: Attempt to start imgtagplus server on port 5017 failed before startup
resource: agentmemory://observation/obs_muxue0sn_9ae76be83632
tags: ["background process management", "server startup", "health checks", "terminal backgrounding restriction", "curl", "imgtagplus server", "error"]
timestamp: 2026-10-07T08:25:06.693647+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 2
confidence: 1
---
# Summary

The attempt to launch the imgtagplus server via a backgrounded shell command was blocked by the terminal tool policy. No server was started and no health data was returned. The next step is to re-run the start in background mode with the correct parameters and verify the endpoints afterward.

## Facts
- Command intended to start the imgtagplus server on 127.0.0.1:5017 using IMGTAGPLUS_PORT=5017 and .venv/bin/python importing imgtagplus.server.start_server.
- Output was redirected to /tmp/hermes-imgtagplus-srv.log and the process ID was written to /tmp/imgtagplus_server.pid.
- Planned health checks were curl requests to /health, /api/models, and /api/system on port 5017.
- Execution failed with exit_code -1 because the foreground terminal command used ampersand backgrounding, which is not allowed.
- The error instructs re-sending without the ampersand using terminal(command="<cmd>", background=true) with notify_on_complete=true for bounded jobs, then running health checks in follow-up terminal calls.

## Concepts
- background process management
- server startup
- health checks
- terminal backgrounding restriction
- curl
- imgtagplus server

## Files
- `/tmp/hermes-imgtagplus-srv.log`
- `/tmp/imgtagplus_server.pid`

_Importance: 2 · Confidence: 1_
