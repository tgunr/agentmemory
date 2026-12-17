---
type: CommandRun
title: Analyze system memory and swap usage
description: Checking for memory pressure and identifying top memory-consuming processes
resource: agentmemory://observation/obs_mta5ahy3_6294cf1f36e2
tags: ["memory pressure", "swap usage", "virtual memory stats", "vm_stat", "commandrun"]
timestamp: 2026-08-26T13:44:07.510653+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

The user attempted to diagnose system memory pressure and identify heavy processes. While memory statistics and high swap usage were successfully retrieved, the process sorting command failed due to OS-specific `ps` flag differences.

## Facts
- System has 2097152 pages available with a 16KB page size.
- High swap activity detected: Swapins (116,883,332) and Swapouts (138,651,440).
- Pages free: 8239; Pages active: 650081; Pages wired down: 309025.
- The `ps aux --sort=-%mem` command failed due to incompatible flags on this system.

## Concepts
- memory pressure
- swap usage
- virtual memory stats
- vm_stat

_Importance: 3 · Confidence: 1_
