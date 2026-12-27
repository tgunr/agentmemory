---
type: Error
title: skill_manage call failed: operations[0] needs an 'action'
description: Tool call-a50d0960-0958-4c59-87f6-06ab38309a47 returned schema validation error
resource: agentmemory://observation/obs_mwusdnc0_4716f53bda19
tags: ["skill_manage tool schema", "API parameter validation", "agent-memory-infrastructure", "error"]
timestamp: 2026-11-24T14:24:56.160023+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

The skill_manage tool was invoked with patch operations for agent-memory-infrastructure documentation, but the operations parameter was formatted as a JSON string instead of an array of action objects. The validator rejected the call because operations[0] lacked an 'action' field. No changes were made; the call must be retried with properly structured operation objects.

## Facts
- Tool: skill_manage
- Error message: operations[0] needs an 'action'.
- Status: error, success: false
- Task ID: 0751993e-1776-48ff-8ed9-bb4ad2f6ae6f
- Tool call ID: call-a50d0960-0958-4c59-87f6-06ab38309a47
- operations was passed as a JSON string rather than a structured array of operation objects
- Operations targeted agent-memory-infrastructure documentation about Kilo model IDs and ResilientProvider circuit breaker

## Concepts
- skill_manage tool schema
- API parameter validation
- agent-memory-infrastructure

## Files
- `agent-memory-infrastructure`

_Importance: 3 · Confidence: 1_
