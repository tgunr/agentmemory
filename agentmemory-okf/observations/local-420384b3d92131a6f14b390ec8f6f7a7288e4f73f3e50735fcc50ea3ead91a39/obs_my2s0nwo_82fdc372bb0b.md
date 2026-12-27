---
type: CommandRun
title: AgentMemory SSH tunnel health check via LaunchAgent and curl
description: Cron task cron:9dfd463ca7d0 verified tunnel plist, pve:3111 listener, and /agentmemory/health endpoint
resource: agentmemory://observation/obs_my2s0nwo_82fdc372bb0b
tags: ["SSH tunnel", "macOS LaunchAgent", "port forwarding", "health check endpoint", "AgentMemory", "commandrun"]
timestamp: 2026-12-25T09:16:42.120020+00:00
source: agentmemory
session_id: local-420384b3d92131a6f14b390ec8f6f7a7288e4f73f3e50735fcc50ea3ead91a39
importance: 5
confidence: 1
---
# Summary

A scheduled cron task executed a diagnostic command to verify the AgentMemory SSH tunnel. It confirmed the macOS LaunchAgent plist configures persistent port forwarding from localhost:3111/3113 to pve.local, confirmed port 3111 is served by an http process on pve, and received a healthy JSON response from the /agentmemory/health endpoint with circuit breaker closed and connection state connected.

## Facts
- Tool: terminal, exit_code 0, duration_ms 590, task_id cron:9dfd463ca7d0:3e77c188115248fe991b5400580fdbf6
- LaunchAgent plist at ~/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist runs ssh -N -T to pve.local with local forwards 127.0.0.1:3111 and 127.0.0.1:3113, RunAtLoad and KeepAlive true, logs to /Users/davec/.agentmemory/tunnel.log
- Port 3111 on pve.local is LISTENING by process "http" pid 2060549; pve systemd services include postfix.service and tailscaled.service active/running
- Health curl to http://127.0.0.1:3111/agentmemory/health returned JSON: circuitBreaker state closed, connectionState connected, function metrics for mem::compress (146579 calls) and mem::summarize (56446 calls)
- AGENTMEMORY_SECRET read from ~/.agentmemory/.env for Authorization Bearer header

## Concepts
- SSH tunnel
- macOS LaunchAgent
- port forwarding
- health check endpoint
- AgentMemory

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist`
- `/Users/davec/.agentmemory/.env`
- `/Users/davec/.agentmemory/tunnel.log`

_Importance: 5 · Confidence: 1_
