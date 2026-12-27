---
type: CommandRun
title: Local server port conflict on 5002; health OK but images API errors
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_mwza2fbt_7190c93541ce
tags: ["port binding conflict", "localhost API health check", "address already in use", "commandrun"]
timestamp: 2026-11-27T17:51:10.361134+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A terminal command probed a local server on port 5002 after a 3-second delay. The health check returned OK, but the images API returned an Internal Server Error, and stderr revealed the server failed to bind to port 5002 because the address was already in use, indicating a port conflict with an existing process.

## Facts
- Command ran: sleep 3; curl http://127.0.0.1:5002/health; curl http://127.0.0.1:5002/api/images?path=/Users/davec/Desktop/DXF/Samples; cat /tmp/server_stderr.log
- Health endpoint returned: {"status":"ok"}
- Images API endpoint returned: Internal Server Error
- Stderr shows bind error: [Errno 48] address already in use on ('0.0.0.0', 5002)
- Command duration: 3281 ms, exit code 0, no error flag
- Task ID: 20261005_021022_78c10e, tool call ID: call-16af4668-982e-4d34-a228-23efdfd6b715

## Concepts
- port binding conflict
- localhost API health check
- address already in use

## Files
- `/tmp/server_stderr.log`

_Importance: 5 · Confidence: 1_
