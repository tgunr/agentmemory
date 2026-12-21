---
type: CommandRun
title: Gateway RPC probe failed: GatewayClient has no request method
description: Diagnostic script probed Hermes gateway RPC methods and exposed an API mismatch.
resource: agentmemory://observation/obs_mvwjn8rt_25150331e8db
tags: ["Hermes gateway client", "Python asyncio RPC probe", "AttributeError", "commandrun"]
timestamp: 2026-10-31T15:16:17.313326+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 4
confidence: 1
---
# Summary

A diagnostic script attempted to call two Hermes gateway RPC methods through GatewayClient. Both calls failed immediately because the client object lacks a request method, indicating the probe used an incorrect client API rather than a gateway hang.

## Facts
- Created and ran /tmp/hermes-rpc-probe.py with the Python venv interpreter at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/bin/python.
- Probe added /Users/davec/.hermes/hermes-agent to sys.path and imported connect_gateway from hermes_cli.gateway_client.
- Gateway connection attached in 0.10 seconds.
- projects.list and session.workspace.move each completed in 0.00 seconds with AttributeError: 'GatewayClient' object has no attribute 'request'.
- No timeout occurred; the probe exited with code 0 despite both RPC calls failing.

## Concepts
- Hermes gateway client
- Python asyncio RPC probe
- AttributeError

## Files
- `/tmp/hermes-rpc-probe.py`

_Importance: 4 · Confidence: 1_
