---
type: CommandRun
title: Agent Memory Health Check
description: Checked agent memory health via terminal
resource: agentmemory://observation/obs_mwtbmvzq_1dd1b968e008
tags: ["agent memory health check", "commandrun"]
timestamp: 2026-11-23T13:48:27.634310+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

The terminal tool executed a command to check the health of the agent memory system. The command used an authorization header, retrieved metrics for functions mem::compress and mem::summarize, and reported a healthy status with specific latency and failure metrics. The circuit breaker was found to be closed, indicating no significant issues.

## Facts
- Used terminal tool
- Command included authorization header with redacted secret
- Visited URL http://127.0.0.1:3111/agentmemory/health
- Output status: healthy

## Concepts
- agent memory health check

## Files
- `http://127.0.0.1:3111/agentmemory/health`

_Importance: 3 · Confidence: 1_
