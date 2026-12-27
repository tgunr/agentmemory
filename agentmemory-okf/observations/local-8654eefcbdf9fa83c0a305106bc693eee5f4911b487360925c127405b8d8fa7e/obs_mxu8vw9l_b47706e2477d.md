---
type: CommandRun
title: SSH connectivity probe to 192.168.88.2 ports 3111/3113 timed out
description: Health checks from mini.local returned no response from either service
resource: agentmemory://observation/obs_mxu8vw9l_b47706e2477d
tags: ["network connectivity", "timeout", "health check", "SSH probe", "agentmemory", "commandrun"]
timestamp: 2026-12-19T09:58:57.561074+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A connectivity probe run from mini.local to 192.168.88.2 found both target ports unreachable. TCP connections to 3111 and 3113 timed out and HTTP health checks returned no response, indicating the host or its services are currently down or network-unreachable.

## Facts
- Command executed via SSH to mini.local probing 192.168.88.2
- TCP connection to 192.168.88.2 port 3111 timed out (nc connectx failed)
- TCP connection to 192.168.88.2 port 3113 timed out (nc connectx failed)
- HTTP GET http://192.168.88.2:3111/agentmemory/livez returned http_code 000
- HTTP GET http://192.168.88.2:3113/ returned http_code 000
- Exit code 28 (Operation timed out), duration ~28.4 seconds

## Concepts
- network connectivity
- timeout
- health check
- SSH probe
- agentmemory

_Importance: 5 · Confidence: 1_
