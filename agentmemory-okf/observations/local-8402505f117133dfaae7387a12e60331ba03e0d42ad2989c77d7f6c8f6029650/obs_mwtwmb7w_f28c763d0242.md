---
type: CommandRun
title: Terminal Server Health Check
description: Checks server status with authorization
resource: agentmemory://observation/obs_mwtwmb7w_f28c763d0242
tags: ["server health check", "commandrun"]
timestamp: 2026-11-23T23:35:52.652806+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 0.9
---
# Summary

The terminal executed a health check command for the server, verifying its status with authorization, and returned a 200 response. The command waited 15s, checked process IDs, and retrieved 500 sessions.

## Facts
- Command: sleep 15; pgrep -fl 'iii --config|dist/index.mjs'; curl server health
- Timeout: 40s

## Concepts
- server health check

## Files
- `http://127.0.0.1:3111/agentmemory/health`
- `http://127.0.0.1:3111/agentmemory/sessions`

_Importance: 4 · Confidence: 0.9_
