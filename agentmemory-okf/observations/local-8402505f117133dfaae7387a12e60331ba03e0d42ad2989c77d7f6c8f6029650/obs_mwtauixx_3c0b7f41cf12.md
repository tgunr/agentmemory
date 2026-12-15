---
type: CommandRun
title: Terminal Command Execution
description: curl with authorization header to check agent memory health
resource: agentmemory://observation/obs_mwtauixx_3c0b7f41cf12
tags: ["circuit breaker metrics", "function performance analysis", "commandrun"]
timestamp: 2026-11-23T13:26:24.350400+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

Agent memory health check executed via terminal command, revealing circuit breaker failures and function performance metrics. Key insights include 1 failure out of 29,547 calls for mem::compress, and 60 successful calls for mem::summarize. System metrics show 0.16% CPU usage and 82MB external memory.

## Facts
- Command: curl -s -H "Authorization: Bearer ${SECRET}" http://127.0.0.1:3111/agentmemory/health | python3 -c "import sys,json; d=json.load(sys.stdin); print(json.dumps(d, indent=1)[:2000])"
- Output contains circuit breaker metrics and function performance data
- File path: http://127.0.0.1:3111/agentmemory

## Concepts
- circuit breaker metrics
- function performance analysis

## Files
- `http://127.0.0.1:3111/agentmemory`

_Importance: 4 · Confidence: 1_
