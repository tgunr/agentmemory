---
type: discovery
title: System audit of cron jobs and error patterns
description: Investigating RuntimeStoreError and invalid_params across agent files and logs
resource: agentmemory://observation/obs_mxolzkvq_766bc4548d6c
tags: ["error handling", "cron jobs", "HTTP 400 Bad Request", "invalid_params", "RuntimeStoreError", "discovery"]
timestamp: 2026-12-15T11:19:07.382947+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 5
confidence: 1
---
# Summary

The user executed a diagnostic command to inspect scheduled cron jobs and grep for 'RuntimeStoreError' and 'invalid_params' in the agent source code and logs. This was likely done to debug session or parameter validation failures within the Hermes agent ecosystem.

## Facts
- Cron jobs are stored in ~/.hermes/cron/jobs.json
- 'invalid_params' is a common error/refusal code used across sessions.py, peer.py, and gateway_mutations.py
- Error patterns found in hermes_cli/web_routers/ and hermes_cli/gateway_plugin_commands.py
- The error 'invalid_params' is frequently associated with HTTP 400 responses

## Concepts
- error handling
- cron jobs
- HTTP 400 Bad Request
- invalid_params
- RuntimeStoreError

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/sessions.py`
- `~/.hermes/hermes-agent/hermes_cli/web_routers/peer.py`
- `~/.hermes/hermes-agent/hermes_cli/gateway_mutations.py`
- `~/.hermes/logs/agent.log`

_Importance: 5 · Confidence: 1_
