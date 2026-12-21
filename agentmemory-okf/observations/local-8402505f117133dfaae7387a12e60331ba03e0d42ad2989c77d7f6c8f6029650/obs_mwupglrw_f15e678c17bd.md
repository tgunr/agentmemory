---
type: Error
title: Local agent memory compression retry endpoint timed out
description: POST to http://127.0.0.1:3111/agentmemory/compression/retry exceeded 30s timeout (exit 124)
resource: agentmemory://observation/obs_mwupglrw_f15e678c17bd
tags: ["HTTP request timeout", "local API endpoint", "agent memory compression", "exit code 124", "error"]
timestamp: 2026-11-24T13:03:15.260989+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A POST request to the local agent memory compression retry service hung and hit the 30-second foreground timeout, producing exit code 124. The curl payload included a session ID and a limit of 5. The service at 127.0.0.1:3111 appears unresponsive or slow, suggesting the compression/retry endpoint may need investigation or a longer timeout/background execution.

## Facts
- Terminal command returned exit code 124 after 30605ms due to timeout
- Target was curl POST to http://127.0.0.1:3111/agentmemory/compression/retry with JSON body containing sessionId and limit:5
- Authorization header was present but redacted as [REDACTED_SECRET]
- Tool output hint suggests raising timeout= or using background=true and notify_on_complete=true

## Concepts
- HTTP request timeout
- local API endpoint
- agent memory compression
- exit code 124

_Importance: 4 · Confidence: 1_
