---
type: CommandRun
title: Gateway heartbeat port discovery shows null TCP port
description: Python script reading /Users/davec/.hermes/state/gateway.heartbeat
resource: agentmemory://observation/obs_mtokd9fc_ab22b5f9aee1
tags: ["gateway heartbeat", "Unix socket IPC", "process state file", "commandrun"]
timestamp: 2026-09-05T15:54:57.105493+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A terminal Python command attempted to extract a heartbeat port from the gateway state file but found JSON metadata instead of a bare port number. The loop_tick_tcp_port field is null while loop_tick_socket is true, meaning the gateway is communicating via Unix socket and has no TCP port assigned. This explains why the port discovery returned None.

## Facts
- Heartbeat file exists at /Users/davec/.hermes/state/gateway.heartbeat
- File contains JSON, not a plain digit: {"pid": 55525, "updated_at": "2026-09-05T15:54:38.704967+00:00", "monotonic": 27974.930668791, "start_time": 1788622081.2705522, "loop_tick_socket": true, "loop_tick_tcp_port": null}
- Gateway process PID is 55525
- loop_tick_tcp_port is null while loop_tick_socket is true, indicating Unix socket IPC instead of TCP
- No active TCP port is currently bound for the gateway heartbeat

## Concepts
- gateway heartbeat
- Unix socket IPC
- process state file

## Files
- `/Users/davec/.hermes/state/gateway.heartbeat`

_Importance: 4 · Confidence: 1_
