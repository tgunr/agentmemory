---
type: file_edit
title: Update AgentMemory-Hermes integration documentation
description: Documenting troubleshooting steps and log rotation
resource: agentmemory://observation/obs_mxmsw4hy_5b4d0b2b3b52
tags: ["troubleshooting documentation", "log rotation", "circuit breaker pattern", "API authentication", "disk-fill prevention", "file_edit"]
timestamp: 2026-12-14T04:56:51.142107+00:00
source: agentmemory
session_id: 20261213_224130_0a0dcb
importance: 5
confidence: 1
---
# Summary

The agent updated the integration documentation to include critical troubleshooting procedures for API authentication failures and log management. This provides users with specific commands to diagnose 401 errors and manage disk space through the existing log rotation script.

## Facts
- Documented 401 INVALID_TOKEN error diagnosis via Kilo gateway and ~/.agentmemory/.env
- Added troubleshooting steps for circuit breaker state and key validation
- Documented log locations: /tmp/agentmemory.stdout.log and /tmp/agentmemory.stderr.log
- Documented log rotation mechanism via ~/.agentmemory/rotate-agentmemory-logs.sh
- Warned about disk-fill risks from info-level logging

## Concepts
- troubleshooting documentation
- log rotation
- circuit breaker pattern
- API authentication
- disk-fill prevention

## Files
- `~/.agentmemory/.env`
- `~/.hermes/.env`
- `/tmp/agentmemory.stdout.log`
- `/tmp/agentmemory.stderr.log`
- `~/.agentmemory/rotate-agentmemory-logs.sh`

_Importance: 5 · Confidence: 1_
