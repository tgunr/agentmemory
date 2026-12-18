---
type: CommandRun
title: Check listening ports on local and remote hosts
description: Network connectivity and port scanning for specific IP ranges
resource: agentmemory://observation/obs_mw53co2y_7f59e5faa60d
tags: ["network port scanning", "lsof", "ssh remote execution", "commandrun"]
timestamp: 2026-11-06T14:50:05.669686+00:00
source: agentmemory
session_id: local-8c9f2a542e55ca80bab001f972e96a2257713dbbc4b2d519d9f4f5ab6a1839f3
importance: 3
confidence: 1
---
# Summary

The user ran a command to identify open ports matching specific IP ranges on both the local machine and a remote machine via SSH. Neither machine returned any active connections matching the specified patterns.

## Facts
- Target IP patterns: 149.137, 104.153, 206.190
- Local machine (MINI) has no matching listening ports
- Remote machine (PRO) at 192.168.88.128 has no matching listening ports

## Concepts
- network port scanning
- lsof
- ssh remote execution

_Importance: 3 · Confidence: 1_
