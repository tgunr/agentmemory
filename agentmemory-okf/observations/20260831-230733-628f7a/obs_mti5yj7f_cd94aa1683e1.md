---
type: Error
title: Terminal command execution blocked
description: Attempted to run health check and process check via curl and pgrep
resource: agentmemory://observation/obs_mti5yj7f_cd94aa1683e1
tags: ["command parser limit", "security blocklist", "health check", "environment variable extraction", "error"]
timestamp: 2026-09-01T04:24:58.295749+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

The agent attempted to run a complex one-liner involving environment variable extraction, a network health check, and process inspection. The system's hardline security policy blocked the command because it exceeded the allowed inline command complexity/size limits.

## Facts
- Command attempted to read AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Command attempted to curl http://127.0.0.1:3111/agentmemory/health with Bearer token
- Command attempted to list processes matching 'dist/index.mjs'
- Execution was blocked by the hardline command parser due to payload size or formatting
- Blocked script saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1788236698-afbc4403.sh

## Concepts
- command parser limit
- security blocklist
- health check
- environment variable extraction

## Files
- `~/.agentmemory/.env`
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788236698-afbc4403.sh`

_Importance: 3 · Confidence: 1_
