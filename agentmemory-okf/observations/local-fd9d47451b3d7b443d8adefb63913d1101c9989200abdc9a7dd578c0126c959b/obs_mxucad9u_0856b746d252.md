---
type: CommandRun
title: Live auth test from pro to pve agentmemory health endpoint
description: Terminal command verified Bearer auth against remote health check via SSH
resource: agentmemory://observation/obs_mxucad9u_0856b746d252
tags: ["Bearer token authentication", "agentmemory health check", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-19T11:34:11.634073+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command performed a live authentication test from pro against pve by SSHing to a remote host and curling the agentmemory health endpoint with a Bearer token. The health check returned HTTP 200 in approximately 5.3 seconds, confirming the auth shim-expanded secret works for cross-environment access.

## Facts
- Command inspected running node /opt/homebrew/bin/agentmemory-mcp processes for AGENTMEMORY_URL environment variables
- SSH connection established to davec@192.168.88.128 with BatchMode=yes
- curl -s -m 60 executed against http://10.1.2.1:3111/agentmemory/health with Authorization Bearer header using a shim-expanded secret
- Health endpoint returned HTTP 200 in 5.294703 seconds
- Exit code 0, no error, duration 6391ms

## Concepts
- Bearer token authentication
- agentmemory health check
- SSH remote command execution

_Importance: 5 · Confidence: 1_
