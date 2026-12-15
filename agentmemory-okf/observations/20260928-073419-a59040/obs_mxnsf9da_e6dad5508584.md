---
type: CommandRun
title: Search logs for invalid_params error
description: Investigating session creation and resumption failures in Hermes logs
resource: agentmemory://observation/obs_mxnsf9da_e6dad5508584
tags: ["log analysis", "path validation", "absolute path", "session management", "invalid_params", "commandrun"]
timestamp: 2026-12-14T21:31:30.478308+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

The user searched the Hermes log directory for "invalid_params" to diagnose system errors. The search revealed repeated warnings in gateway.log where session operations are refused because the 'cwd' field is not being provided as a valid absolute path.

## Facts
- Errors found in ~/.hermes/logs/gateway.log
- Error message: "invalid_params field=cwd detail=must be an absolute path to an existing directory"
- Affected operations: session.create, session.resume, and cron.submit
- The 'cwd' (current working directory) parameter is failing validation because it is not an absolute path to an existing directory

## Concepts
- log analysis
- path validation
- absolute path
- session management
- invalid_params

## Files
- `~/.hermes/logs/gateway.log`

_Importance: 6 · Confidence: 1_
