---
type: CommandRun
title: API Health Check
description: Check agent memory health via curl with authorization
resource: agentmemory://observation/obs_mwtbpfx0_55c244c925bd
tags: ["commandrun"]
timestamp: 2026-11-23T13:50:26.768222+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 0.75
---
# Summary

The terminal executed a command to check agent memory health, using a redacted authorization token, and received a response with compression metrics. The output shows 52.9% failure rate, indicating potential issues with the agent's memory management.

## Facts
- Command used [REDACTED_SECRET]
- Endpoint: http://127.0.0.1:3111/agentmemory/health

## Files
- `http://127.0.0.1:3111/agentmemory/health`

_Importance: 6 · Confidence: 0.75_
