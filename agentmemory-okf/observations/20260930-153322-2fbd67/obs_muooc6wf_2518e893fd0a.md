---
type: CommandRun
title: Port 5000 occupied by macOS Control Center; port 5001 returns 404
description: Diagnostic check of local ports 5000 and 5001
resource: agentmemory://observation/obs_muooc6wf_2518e893fd0a
tags: ["port conflict", "macOS AirPlay Receiver", "port 5000", "HTTP 404", "commandrun"]
timestamp: 2026-09-30T22:25:48.013759+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 4
confidence: 1
---
# Summary

A diagnostic command found that port 5000 is occupied by macOS Control Center (AirPlay Receiver, PID 4796), explaining why an app expected on port 5000 is not reachable there. A request to port 5001 succeeded in connecting but returned HTTP 404, indicating a service is running on 5001 without a handler for the root path.

## Facts
- Port 5000 (commplex-main) is in LISTEN state held by process "ControlCe" (PID 4796, user davec) on both IPv4 and IPv6
- The listener on port 5000 is macOS Control Center / AirPlay Receiver, not the application under development
- HTTP GET to http://127.0.0.1:5001/ returned status code 404
- No application server is listening on port 5000

## Concepts
- port conflict
- macOS AirPlay Receiver
- port 5000
- HTTP 404

_Importance: 4 · Confidence: 1_
