---
type: CommandRun
title: Analyze agentmemory error logs
description: Investigating summarization failures and circuit breaker events
resource: agentmemory://observation/obs_mxmssokr_53ea40023198
tags: ["circuit breaker pattern", "memory summarization", "circuit_breaker_open", "mem:summary:repairs", "commandrun"]
timestamp: 2026-12-14T04:54:10.539049+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 6
confidence: 1
---
# Summary

The command inspected agentmemory logs to diagnose summarization failures. The logs reveal a high volume of errors specifically due to an open circuit breaker in the memory summary repair process.

## Facts
- 568 instances of 'Summarize failed' detected in /tmp/agentmemory.stderr.log
- Errors are caused by 'circuit_breaker_open'
- Affected event_scope: mem:summary:repairs

## Concepts
- circuit breaker pattern
- memory summarization
- circuit_breaker_open
- mem:summary:repairs

## Files
- `/tmp/agentmemory.stderr.log`
- `/tmp/agentmemory.stdout.log`

_Importance: 6 · Confidence: 1_
