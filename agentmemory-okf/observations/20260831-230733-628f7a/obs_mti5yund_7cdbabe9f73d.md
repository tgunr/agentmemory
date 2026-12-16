---
type: file_write
title: Create health check script
description: Generated a bash script to verify AgentMemory service health
resource: agentmemory://observation/obs_mti5yund_7cdbabe9f73d
tags: ["health check", "bash scripting", "service monitoring", "environment variables", "file_write"]
timestamp: 2026-09-01T04:25:13.125443+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

A bash script was created at /tmp/am-health-check.sh to automate the verification of the local AgentMemory service. This allows for quick checking of both API responsiveness and process status.

## Facts
- Script extracts AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Uses curl to check http://127.0.0.1:3111/agentmemory/health with Bearer token
- Lists running processes for dist/index.mjs to verify service PID

## Concepts
- health check
- bash scripting
- service monitoring
- environment variables

## Files
- `/tmp/am-health-check.sh`

_Importance: 3 · Confidence: 1_
