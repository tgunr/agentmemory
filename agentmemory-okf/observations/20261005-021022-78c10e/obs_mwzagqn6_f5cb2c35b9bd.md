---
type: CommandRun
title: Verified Python service listener and health on port 5002
description: post_tool_call hook output from terminal command
resource: agentmemory://observation/obs_mwzagqn6_f5cb2c35b9bd
tags: ["port listener verification", "HTTP health check", "IPv4/IPv6 network connectivity", "lsof", "curl", "commandrun"]
timestamp: 2026-11-27T18:02:18.210912+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 5
confidence: 1
---
# Summary

A terminal command verified that a Python service is listening on TCP port 5002 and responding with {"status":"ok"} to HTTP health checks over IPv6 (::1), IPv4 loopback (127.0.0.1), localhost, and the LAN interface (192.168.88.7). The lsof output confirmed python3.1 PID 16791 holds the listener on *:5002. All checks succeeded with exit code 0.

## Facts
- Command ran: sleep 3; lsof -iTCP:5002 -sTCP:LISTEN -n -P; curl health checks on ::1, 127.0.0.1, localhost, 192.168.88.7 port 5002
- python3.1 process PID 16791 (user davec) listening on TCP *:5002 via IPv6
- Health endpoint returned {"status":"ok"} for IPv6 ::1, IPv4 127.0.0.1, localhost, and LAN IPv4 192.168.88.7
- Exit code 0, no error, duration 3490 ms
- task_id: 20261005_021022_78c10e, tool_call_id: call_6adb5d216e21445aa6de15be

## Concepts
- port listener verification
- HTTP health check
- IPv4/IPv6 network connectivity
- lsof
- curl

_Importance: 5 · Confidence: 1_
