---
type: CommandRun
title: Check hermes-cli serve command help
description: Remote execution via SSH to inspect hermes-cli server options
resource: agentmemory://observation/obs_mu1j0ajr_5c27cf9bb4c9
tags: ["JSON-RPC", "WebSocket gateway", "CLI arguments", "hermes-cli", "commandrun"]
timestamp: 2026-09-14T17:37:52.732446+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 4
confidence: 1
---
# Summary

The user executed a remote SSH command to retrieve the help documentation for the hermes-cli serve module. This clarifies the available configuration flags for the JSON-RPC/WebSocket gateway, specifically noting security changes regarding the --insecure flag and the build process.

## Facts
- Command: hermes serve
- Default port: 9119
- Default host: 127.0.0.1
- --insecure flag is deprecated/no-op as of June 2026 hardening; public binds require auth
- --skip-build option allows serving existing dist without npm build step

## Concepts
- JSON-RPC
- WebSocket gateway
- CLI arguments
- hermes-cli

## Files
- `/home/davec/.hermes/hermes-agent/venv/bin/python3`

_Importance: 4 · Confidence: 1_
