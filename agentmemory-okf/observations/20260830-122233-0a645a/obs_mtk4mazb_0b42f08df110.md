---
type: CommandRun
title: Port 9090 conflict on pve.local - proxy bind failed
description: SSH diagnostic checked port status and llama_proxy logs
resource: agentmemory://observation/obs_mtk4mazb_0b42f08df110
tags: ["port conflict", "socket bind error", "Errno 98", "address already in use", "proxy service", "commandrun"]
timestamp: 2026-09-02T13:23:00.501284+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH diagnostic command to pve.local confirmed port 9090 is actively listening, while the llama_proxy application logs reveal it failed to bind to 127.0.0.1:9090 due to an address already in use error (Errno 98). The proxy process started and reached application startup complete, then encountered the bind conflict and shut down cleanly. This indicates another service is occupying port 9090, preventing the llama proxy from starting.

## Facts
- Port 9090 is LISTENING on all interfaces (*:9090) on pve.local
- /tmp/llama_proxy.log shows ERROR: [Errno 98] address already in use on ('127.0.0.1', 9090)
- Proxy process 2347457 started, completed startup, then shut down due to the bind conflict
- SSH command used ss/netstat to check port 9090 and tail -10 on the proxy log

## Concepts
- port conflict
- socket bind error
- Errno 98
- address already in use
- proxy service

## Files
- `/tmp/llama_proxy.log`

_Importance: 5 · Confidence: 1_
