---
type: CommandRun
title: Memory pressure and swap diagnostics on macOS
description: Diagnostic snapshot of system memory, swap, and mapped files
resource: agentmemory://observation/obs_mta5eins_e5b4611378d0
tags: ["memory pressure", "swap usage", "macOS memory management", "lsof diagnostics", "commandrun"]
timestamp: 2026-08-26T13:47:15.020454+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Ran a memory diagnostic command on a macOS system. Memory is 62% free but swap is nearly exhausted (14.1 GB of 15.4 GB used), indicating heavy memory pressure over time despite current free percentage. The attempted lsof query for large memory-mapped files failed due to unsupported -s memsize syntax in lsof 4.91.

## Facts
- Total physical memory: 34359738368 bytes (32 GiB), 2097152 pages at 16384-byte page size
- Pages free: 730604; pages active: 281071; pages inactive: 274240; wired down: 565296
- System-wide memory free percentage: 62%
- Swap usage: total 15360.00M, used 14106.06M, free 1253.94M (encrypted)
- Swap activity (cumulative): 116892920 swapins, 139146036 swapouts
- Compressor: 193492 pages used; 1399279935 pages compressed, 1277098478 decompressed (cumulative)
- lsof -s memsize invocation failed: lsof 4.91 does not support "memsize" protocol syntax

## Concepts
- memory pressure
- swap usage
- macOS memory management
- lsof diagnostics

_Importance: 5 · Confidence: 1_
