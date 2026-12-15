---
type: Error
title: process_manage tool call failure
description: Failed attempt to use wait action with incorrect parameters
resource: agentmemory://observation/obs_mx4hhas9_8b71fb50fcc2
tags: ["tool parameter mismatch", "process management", "API error handling", "error"]
timestamp: 2026-12-01T09:17:32.505632+00:00
source: agentmemory
session_id: local-4866c6621b3bd0a92f33ea1897c1174b3e7f7a49728b1099001dba08b5dfa6dd
importance: 3
confidence: 1
---
# Summary

The tool call to process_manage failed because the 'wait' action requires a 'session_id' which was not provided. Additionally, 'subagent_id' was passed as an invalid parameter and ignored.

## Facts
- Tool name: process_manage
- Action attempted: wait
- Error message: session_id is required for wait
- Invalid parameter used: subagent_id (not a valid parameter for this tool)
- Valid parameters for process_manage: action, session_id, data, timeout, offset, acknowledge, limit

## Concepts
- tool parameter mismatch
- process management
- API error handling

_Importance: 3 · Confidence: 1_
