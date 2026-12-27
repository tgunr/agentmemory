---
type: CommandRun
title: Port 8642 health check refused on pro.local and localhost
description: Terminal diagnostic via SSH and local cURL
resource: agentmemory://observation/obs_mxuel6qj_dfbaef27e7b3
tags: ["SSH health check", "cURL HTTP diagnostics", "port 8642", "macOS version", "Node.js version", "commandrun"]
timestamp: 2026-12-19T12:38:35.611655+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 3
confidence: 1
---
# Summary

A diagnostic terminal command checked whether a service on port 8642 was reachable, both over SSH on pro.local and locally. Both health checks returned connection refused with HTTP code 000, indicating the service is not listening. The remote machine is running macOS 27.0 with Node.js v26.7.0.

## Facts
- Executed terminal command with 20s timeout SSHing to pro.local and running local cURL
- Remote health check http://127.0.0.1:8642/health on pro.local returned HTTP 000 / connection refused
- Remote host macOS product version is 27.0
- Remote host Node.js version is v26.7.0
- Local health check http://127.0.0.1:8642/health returned HTTP 000 / connection refused
- Command completed with exit code 0 and no error

## Concepts
- SSH health check
- cURL HTTP diagnostics
- port 8642
- macOS version
- Node.js version

_Importance: 3 · Confidence: 1_
