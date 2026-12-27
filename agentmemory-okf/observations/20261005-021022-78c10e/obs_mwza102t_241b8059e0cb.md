---
type: CommandRun
title: Local image API returns Internal Server Error
description: curl request to http://127.0.0.1:5002/api/images failed with HTTP 500
resource: agentmemory://observation/obs_mwza102t_241b8059e0cb
tags: ["HTTP API", "curl", "Internal Server Error", "local server", "commandrun"]
timestamp: 2026-11-27T17:50:03.941574+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

A curl request to the local image API endpoint returned an Internal Server Error, indicating the server-side image listing service failed while handling the path /Users/davec/Desktop/DXF/Samples. The terminal command itself completed successfully (exit code 0), but the HTTP response was a 500 error, suggesting a backend issue rather than a client connectivity problem.

## Facts
- Executed curl -s -m 10 against http://127.0.0.1:5002/api/images?path=/Users/davec/Desktop/DXF/Samples
- Server responded with "Internal Server Error"
- Command exit code was 0 with no shell error; the failure is HTTP-level
- Output truncated to first 500 bytes via head -c 500
- task_id: 20261005_021022_78c10e, tool_call_id: call-71c4feb2-687b-4470-ad73-1a13de90616f

## Concepts
- HTTP API
- curl
- Internal Server Error
- local server

## Files
- `/Users/davec/Desktop/DXF/Samples`

_Importance: 3 · Confidence: 1_
