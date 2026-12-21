---
type: CommandRun
title: Probe agentmemory export endpoint returned HTTP 405
description: curl request to local agentmemory export endpoint with no response body
resource: agentmemory://observation/obs_mutjbbn2_efa8df3d0ddd
tags: ["HTTP 405 Method Not Allowed", "curl", "agentmemory export API", "localhost port 3111", "commandrun"]
timestamp: 2026-10-04T08:04:00.298656+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261004_030009
importance: 3
confidence: 1
---
# Summary

A local probe was made to the agentmemory export service on port 3111. The server rejected the request with HTTP 405 Method Not Allowed and returned no body, indicating the endpoint exists but the default GET method is not accepted. This may require changing the request method or checking the API usage before retrying.

## Facts
- Command used curl with --max-time 60 against http://127.0.0.1:3111/agentmemory/export.
- Response was HTTP 405 with 0 downloaded bytes.
- Command exited with code 0 and no error message.
- Output was written to /tmp/okf_probe.txt, which was empty based on byte count.
- curl used its default GET method unless overridden, so the endpoint may require a different HTTP method.

## Concepts
- HTTP 405 Method Not Allowed
- curl
- agentmemory export API
- localhost port 3111

## Files
- `/tmp/okf_probe.txt`

_Importance: 3 · Confidence: 1_
