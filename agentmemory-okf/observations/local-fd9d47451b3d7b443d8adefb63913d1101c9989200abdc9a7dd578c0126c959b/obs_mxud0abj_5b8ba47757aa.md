---
type: CommandRun
title: Checked agentmemory data dir and running processes
description: Directory missing; agentmemory processes present
resource: agentmemory://observation/obs_mxud0abj_5b8ba47757aa
tags: ["agentmemory", "process inspection", "commandrun"]
timestamp: 2026-12-19T11:54:20.863453+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 1
---
# Summary

A diagnostic command checked whether the agentmemory data directory exists and listed relevant processes. The data directory is absent, while agentmemory-related iii:c and iii:e processes plus a node main thread are running.

## Facts
- /opt/mcp/agentmemory/data/ does not exist
- Process 3218017: iii:c:ag~841a6e running
- Process 3218091: iii:e:ag~841a6e running
- Process 3218501: node-MainThread running
- Command exit code 0

## Concepts
- agentmemory
- process inspection

## Files
- `/opt/mcp/agentmemory/data/`

_Importance: 2 · Confidence: 1_
