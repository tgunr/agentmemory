---
type: CommandRun
title: Memory pressure snapshot on macOS
description: memory_pressure output showing swap and compressor statistics
resource: agentmemory://observation/obs_mtber1cr_afe3c29e3ed9
tags: ["memory pressure", "swap I/O", "VM compression", "macOS memory statistics", "commandrun"]
timestamp: 2026-08-27T10:56:41.876013+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 2
confidence: 1
---
# Summary

A diagnostic memory_pressure command was run to capture the system's wired/compressed memory state. Very low free pages and extremely high swap-in/swap-out counts indicate heavy memory pressure and significant swapping, which is relevant for diagnosing performance or resource issues.

## Facts
- Total system memory reported as 34359738368 bytes, with 2097152 pages at a page size of 16384 bytes (~32 GB).
- Pages free: 6396; purgeable: 6; purged: 160807787.
- Swap-ins: 150484793; swap-outs: 175834076.
- Pages active: 183624; inactive: 177845; speculative: 5471; throttled: 0; wired down: 1119919.
- Compressor: 557615 pages used by compressor.
- Command exited with code 0 and no error.

## Concepts
- memory pressure
- swap I/O
- VM compression
- macOS memory statistics

_Importance: 2 · Confidence: 1_
