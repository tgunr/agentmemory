---
type: CommandRun
title: Diagnose Hermes Gateway health and process state
description: Checking launchctl, running processes, and gateway logs
resource: agentmemory://observation/obs_mvum2fux_a38df5e0aef0
tags: ["service lifecycle management", "launchctl", "gateway health check", "Hermes Gateway", "commandrun"]
timestamp: 2026-10-30T06:48:33.221469+00:00
source: agentmemory
session_id: 20261030_014458_fc51f2
importance: 5
confidence: 1
---
# Summary

A diagnostic command was run to inspect the Hermes Gateway's health. The health check failed (000), and logs show the gateway is in a cycle of exiting and being revived by a service manager, though the control socket is active.

## Facts
- The `curl` health check to http://127.0.0.1:8642/health returned status code 000 (failed to connect).
- Gateway logs indicate the service recently exited with code 1 and was attempting a restart.
- The gateway control socket is listening at /Users/davec/.hermes/gateway.sock.
- Multiple shell scripts are currently running `launchctl kickstart` for ai.hermes.gateway.
- launchctl shows service: application.com.nousresearch.hermes.902454676.902454679

## Concepts
- service lifecycle management
- launchctl
- gateway health check
- Hermes Gateway

## Files
- `~/.hermes/logs/gateway.log`
- `~/.hermes/gateway.sock`

_Importance: 5 · Confidence: 1_
