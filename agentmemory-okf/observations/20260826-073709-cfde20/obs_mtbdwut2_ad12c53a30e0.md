---
type: discovery
title: Analyze Python process resource usage
description: Profiling active Python processes and their memory footprints
resource: agentmemory://observation/obs_mtbdwut2_ad12c53a30e0
tags: ["process profiling", "memory footprint", "RSS (Resident Set Size)", "MCP watchdog", "TurboQuant-MLX", "discovery"]
timestamp: 2026-08-27T10:33:13.715643+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic script to audit the system's Python process landscape. The results reveal that while most memory is consumed by a single MLX model server, the system maintains a high number of MCP stdio watchdog processes managed by various gateway/session parents.

## Facts
- Total Python processes: 190
- Total RSS memory usage: 3.2 GB
- Largest consumer: TurboQuant-MLX model server (1826.3 MB)
- Highest process count: MCP stdio watchdog (168 processes)
- MCP watchdogs are spawned by 14 distinct parent PIDs

## Concepts
- process profiling
- memory footprint
- RSS (Resident Set Size)
- MCP watchdog
- TurboQuant-MLX

_Importance: 3 · Confidence: 1_
