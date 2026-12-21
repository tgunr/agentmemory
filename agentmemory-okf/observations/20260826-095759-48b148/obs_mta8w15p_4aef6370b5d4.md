---
type: CommandRun
title: macOS memory stats: vm_stat parse vs memory_pressure
description: Diagnostic command comparing vm_stat page counts with memory_pressure output on a 32 GB macOS system
resource: agentmemory://observation/obs_mta8w15p_4aef6370b5d4
tags: ["vm_stat parsing", "memory_pressure", "macOS memory management", "page size", "memory pressure monitoring", "commandrun"]
timestamp: 2026-08-26T15:24:51.020222+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 3
confidence: 1
---
# Summary

The command parsed vm_stat page counts into memory figures and cross-checked them with memory_pressure. The vm_stat parse showed only about 0.04 GB free but 6.60 GB wired and 7.10 GB app-used, while memory_pressure confirmed a 32 GB machine with very little free memory. The 16x page-size discrepancy between the awk constant (262144) and the system's 16384-byte pages means the GB numbers should be treated as suspect.

## Facts
- awk parse of vm_stat used a hardcoded page size of 262144 bytes (256 KB) to convert page counts to GB
- Reported values: free+speculative 0.04 GB, active 0.26 GB, inactive 0.24 GB, wired 6.60 GB, purgeable 0.00 GB, app-usable free 0.04 GB, app-used 7.10 GB
- memory_pressure reports total memory 34359738368 bytes (2097152 pages at 16384 bytes/page), i.e. 32 GB RAM
- memory_pressure stats: Pages free 5033, Pages purgeable 12, Pages purged 100747607
- Page-size mismatch: 262144 vs 16384 is 16x, so vm_stat-derived GB figures may be scaled incorrectly

## Concepts
- vm_stat parsing
- memory_pressure
- macOS memory management
- page size
- memory pressure monitoring

_Importance: 3 · Confidence: 1_
