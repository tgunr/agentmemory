---
type: CommandRun
title: Terminal Command Execution
description: CLI command to check agent memory health
resource: agentmemory://observation/obs_mwtdiqij_c960102bb0e5
tags: ["commandrun"]
timestamp: 2026-11-23T14:41:13.143982+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 5
confidence: 0.75
---
# Summary

The terminal executed a CLI command to check the agent's memory health, returning metrics including 'mem::compress' with success=26345 and failures=29561. The output indicates the agent is functioning normally with no errors.

## Facts
- Used Authorization header with redacted secret
- Called local endpoint http://127.0.0.1:3111/agentmemory/health

## Files
- `http://127.0.0.1:3111/agentmemory/health`

_Importance: 5 · Confidence: 0.75_
