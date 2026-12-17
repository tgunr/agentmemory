---
type: Error
title: Memory tool usage error
description: Attempted to read memory with invalid action
resource: agentmemory://observation/obs_mtqu1afn_017666d8463a
tags: ["API error", "tool usage", "error"]
timestamp: 2026-09-07T06:01:07.089562+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_010059
importance: 2
confidence: 0.9
---
# Summary

An attempt was made to read the memory contents using the 'read' action, which resulted in an error. The tool documentation indicates that only 'add', 'replace', and 'remove' actions are valid.

## Facts
- The 'memory' tool does not support the 'read' action
- Supported actions for the memory tool are 'add', 'replace', and 'remove'

## Concepts
- API error
- tool usage

_Importance: 2 · Confidence: 0.9_
