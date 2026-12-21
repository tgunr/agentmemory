---
type: CommandRun
title: Node.js server listening on port 8443
description: Diagnostic check for the process listening on TCP port 8443 and the Node.js server process
resource: agentmemory://observation/obs_mtr3auhm_7367ce1bd93e
tags: ["lsof", "TCP port listening", "Node.js server", "process identification", "commandrun"]
timestamp: 2026-09-07T10:20:29.524831+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 2
confidence: 1
---
# Summary

A diagnostic command checked which process was listening on TCP port 8443 and identified the Node.js server process. The listener and server process are the same PID, 73982.

## Facts
- lsof reported node PID 73982 (user davec) listening on TCP *:8443 via IPv6.
- ps aux showed PID 73982 running "node server.js".
- The command exited with code 0.

## Concepts
- lsof
- TCP port listening
- Node.js server
- process identification

_Importance: 2 · Confidence: 1_
