---
type: CommandRun
title: imgtagplus server failed to bind port 5000
description: Smoke test started imgtagplus.server in sandbox /tmp/imgtagplus-smoke, but the port was already occupied
resource: agentmemory://observation/obs_muokusva_53fe82de7308
tags: ["port binding conflict", "lsof port inspection", "Python socket bind Errno 48", "sandbox smoke test", "commandrun"]
timestamp: 2026-09-30T20:48:17.827720+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 3
confidence: 1
---
# Summary

A smoke test tried to launch the imgtagplus server but could not bind port 5000 because two other processes were already listening there. This blocks server startup verification, so the port must be freed or the test must use a different port.

## Facts
- Attempted to start imgtagplus.server via /tmp/imgtagplus-venv/bin/python in sandbox directory /tmp/imgtagplus-smoke, working directory /Users/davec/Desktop/DXF/imgtagplus
- Binding to 0.0.0.0:5000 failed with Errno 48: address already in use
- lsof showed existing listeners on TCP port 5000: ControlCe PID 4796 on IPv4 and IPv6 TCP *:5000, and python3.1 PID 88405 on 127.0.0.1:5000
- Command was flagged by security scan for inline interpreter and nested executable body, then auto-approved by smart approval

## Concepts
- port binding conflict
- lsof port inspection
- Python socket bind Errno 48
- sandbox smoke test

_Importance: 3 · Confidence: 1_
