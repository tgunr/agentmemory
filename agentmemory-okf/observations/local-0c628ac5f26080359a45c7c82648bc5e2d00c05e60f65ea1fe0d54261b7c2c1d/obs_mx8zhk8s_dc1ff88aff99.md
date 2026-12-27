---
type: FileRead
title: Read gateway_supervised_restart.py restart logic
description: /Users/davec/.hermes/hermes-agent/hermes_cli/gateway_supervised_restart.py
resource: agentmemory://observation/obs_mx8zhk8s_dc1ff88aff99
tags: ["supervised gateway restart", "SIGUSR1 drain", "external supervisor (launchd/systemd)", "gateway_declares_external_supervisor", "_wait_for_supervised_gateway_replacement", "fileread"]
timestamp: 2026-12-04T12:52:42.556248+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 6
confidence: 1
---
# Summary

Read the supervised restart module that implements graceful gateway restart under external supervisors. The code defines detection of externally-supervised gateways and waits for the supervisor to spawn a replacement with a fresh PID, avoiding the bug where the restart CLI stamped its own PID and blocked supervisor respawn.

## Facts
- File read at path /Users/davec/.hermes/hermes-agent/hermes_cli/gateway_supervised_restart.py
- Module handles ``hermes gateway restart`` for gateways owned by an external supervisor (launchd/systemd/KeepAlive)
- Function gateway_declares_external_supervisor(pid, home) detects external supervisor via control socket identify answer or --external-supervisor argv marker
- SUPERVISED_REPLACEMENT_VERIFY_TIMEOUT = 15.0 seconds matches launchd supervision budget
- Function _wait_for_supervised_gateway_replacement polls for a fresh supervised PID after SIGUSR1 drain
- Previous manual fallback stamped CLI PID as gateway, causing supervisor respawn to refuse with \"Gateway already running\" (#110637)
- Success is a fresh supervised PID, never the bare exit of the restart process

## Concepts
- supervised gateway restart
- SIGUSR1 drain
- external supervisor (launchd/systemd)
- gateway_declares_external_supervisor
- _wait_for_supervised_gateway_replacement

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_supervised_restart.py`

_Importance: 6 · Confidence: 1_
