---
type: CommandRun
title: Analyze recovery log
description: Checking progress of targeted recovery process
resource: agentmemory://observation/obs_mwtz1u3t_030a6f5509ea
tags: ["data recovery", "log analysis", "parse error", "commandrun"]
timestamp: 2026-11-24T00:43:56.201144+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

The user inspected a subset of the recovery log using sed. The results show a high failure rate (137 out of 168) with a consistent error pattern of 'parse_failed' across many observation IDs.

## Facts
- Total attempted recoveries: 168
- Total recovered: 31
- Total failed: 137
- Failure reason for remaining items: parse_failed
- Log file inspected: /tmp/recover_targeted.log

## Concepts
- data recovery
- log analysis
- parse error

## Files
- `/tmp/recover_targeted.log`

_Importance: 4 · Confidence: 1_
