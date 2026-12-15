---
type: CommandRun
title: Terminal Command Run
description: curl POST to agent memory summarize endpoint
resource: agentmemory://observation/obs_mwtdjc4i_5812a92ef841
tags: ["agent memory", "summarize endpoint", "commandrun"]
timestamp: 2026-11-23T14:41:41.147608+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 0.9
---
# Summary

The agent attempted to summarize a session via a POST request to the /agentmemory/session/summarize endpoint, but received an HTTP 404 error, indicating the endpoint is not accessible.

## Facts
- Command: curl -s -w "HTTP:%{http_code}" -X POST...
- Authorization header with secret [REDACTED_SECRET]

## Concepts
- agent memory
- summarize endpoint

## Files
- `/var/log/terminal/output.log`

_Importance: 6 · Confidence: 0.9_
