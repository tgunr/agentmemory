---
type: CommandRun
title: Identify running Hermes services and listening ports
description: Checking for hermes serve or gateway processes and port occupancy
resource: agentmemory://observation/obs_mt4o6vxc_468a4659e2ef
tags: ["process monitoring", "port scanning", "hermes service", "commandrun"]
timestamp: 2026-08-22T17:46:34.652582+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 3
confidence: 0.9
---
# Summary

The user ran a diagnostic command to locate 'hermes' related services and check for open ports in the 60000 range. This was used to verify the current state of the hermes server/gateway environment.

## Facts
- The command successfully found active processes via pgrep/grep.
- A process named 'BetterTou' (PID 14571) is listening on 127.0.0.1:64832.

## Concepts
- process monitoring
- port scanning
- hermes service

_Importance: 3 · Confidence: 0.9_
