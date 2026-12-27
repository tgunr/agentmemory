---
type: CommandRun
title: Agentmemory health check and /Volumes/AI disk status
description: Diagnostic via execute_code inspecting smbfs mount, trashed agentmemory dist, and remote server health
resource: agentmemory://observation/obs_mxvy2wem_20d5557ac190
tags: ["agentmemory", "health check", "smbfs mount", "circuit breaker", "mem::compress", "mem::summarize", "commandrun"]
timestamp: 2026-12-20T14:32:00.907834+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 7
confidence: 1
---
# Summary

A diagnostic run checked the /Volumes/AI smbfs volume, an agentmemory install in the trash directory, and a remote agentmemory server health endpoint. The server is connected with a closed circuit breaker, but mem::compress and mem::summarize show high failure counts and elevated latencies, indicating possible operational issues worth investigating.

## Facts
- /Volumes/AI is an smbfs mount from //davec@SAMBA/ai mounted at /Volumes/ai: 1.6Ti total, 517Gi used, 1.1Ti available, 32% utilization
- Bundled agentmemory dist files exist under ~/.Trash/MCP_Local/agentmemory/dist (cli.mjs, config chunk O331hYC1, compression-recovery chunk BAXxGCnA, etc.)
- /Volumes/AI/agentmemory resolves to /Volumes/ai/agentmemory
- Health endpoint http://10.1.2.1:3111/agentmemory/health returned connectionState connected, circuit breaker closed, CPU 56 cores at 0.23%
- mem::compress: 118,738 total calls, 49,077 success, 69,661 failures, avg latency ~16.4s, avg quality 99.95
- mem::summarize: 55,637 total calls, 10,392 success, 45,245 failures, avg latency ~4.5s, avg quality 96.99
- Auth for the health call used AGENTMEMORY_SECRET read from ~/.agentmemory/.env

## Concepts
- agentmemory
- health check
- smbfs mount
- circuit breaker
- mem::compress
- mem::summarize

## Files
- `/Volumes/ai/agentmemory`
- `~/.Trash/MCP_Local/agentmemory/dist`
- `~/.agentmemory/.env`

_Importance: 7 · Confidence: 1_
