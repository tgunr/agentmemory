---
type: CommandRun
title: Terminal Command Execution
description: Curl request to check agent memory health
resource: agentmemory://observation/obs_mwtcfzzv_4be163c2f8b1
tags: ["compression", "commandrun"]
timestamp: 2026-11-23T14:11:05.846937+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 6
confidence: 0.9
---
# Summary

A terminal command executed a curl request to an API endpoint to monitor agent memory health, resulting in metrics showing compression performance (avgLatencyMs=29716.1, fail_pct=52.9). The command returned exit code 0 with no errors.

## Facts
- Command used a redacted authorization token
- Requested URL: http://127.0.0.1:3111/agentmemory/health

## Concepts
- compression

## Files
- `http://127.0.0.1:3111/agentmemory/health`

_Importance: 6 · Confidence: 0.9_
