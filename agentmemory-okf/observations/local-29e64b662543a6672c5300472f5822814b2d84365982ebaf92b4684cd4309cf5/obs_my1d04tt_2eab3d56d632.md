---
type: CommandRun
title: Agentmemory health check and crash log inspection
description: Local agentmemory instance health via HTTP API on port 3111
resource: agentmemory://observation/obs_my1d04tt_2eab3d56d632
tags: ["agentmemory health check", "HTTP API monitoring", "Node.js process monitoring", "crash log analysis", "bearer token auth", "commandrun"]
timestamp: 2026-12-24T09:28:36.977778+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 4
confidence: 1
---
# Summary

A terminal command queried the agentmemory health API at http://127.0.0.1:3111/agentmemory/health using a bearer token from the .env file, confirming the instance is healthy after 193 seconds uptime. The same command inspected crash logs showing 34 unexpected exits with recent exit statuses 1 and 134, and verified the node process (PID 2020038) running dist/index.mjs with RSS around 2.2 GB.

## Facts
- Health endpoint returned status healthy with uptime 193 seconds
- Memory stats: RSS 2209 MB, heapUsed 818 MB, heapLimit 4496 MB
- Compose log contains 34 "exited unexpectedly" crash entries
- Recent crash exit statuses: 1, 134, 134
- Node process PID 2020038 running /usr/bin/node dist/index.mjs for 03:15
- Authorization used AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env

## Concepts
- agentmemory health check
- HTTP API monitoring
- Node.js process monitoring
- crash log analysis
- bearer token auth

## Files
- `/home/davec/.agentmemory/.env`
- `/home/davec/.agentmemory/compose-3111.log`

_Importance: 4 · Confidence: 1_
