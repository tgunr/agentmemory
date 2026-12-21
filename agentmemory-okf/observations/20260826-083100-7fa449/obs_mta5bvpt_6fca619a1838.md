---
type: CommandRun
title: macOS memory diagnostic: 32 GB RAM, 65% free, heavy swap history
description: Ran sysctl/memory_pressure/ps to profile machine memory and top RSS processes
resource: agentmemory://observation/obs_mta5bvpt_6fca619a1838
tags: ["macOS memory_pressure", "sysctl hw.memsize", "RSS measurement", "swap in/out counters", "memory compressor", "ps sort key bug", "commandrun"]
timestamp: 2026-08-26T13:45:12.015125+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

The agent profiled memory on a 32 GB Apple Silicon macOS host using sysctl for total RAM, memory_pressure for page/compressor/swap stats, and ps for top RSS processes. Overall memory looks comfortable (65% free) but cumulative swapin/swapout and compressor decompression counters are extremely high, indicating long-running heavy memory pressure over the machine's uptime. The top-process table is unusable because sort targeted column 2 (comm) rather than column 3 (rss), so any conclusion about which processes consume memory must be re-run with the corrected sort key.

## Facts
- Total physical RAM: 34359738368 bytes (32 GB); page size 16384 bytes (Apple Silicon)
- System-wide memory free percentage reported as 65%
- Pages free: 8269; pages purgeable: 31393; pages purged: 95931752
- Pages active: 664254, inactive: 663464, speculative: 1485, throttled: 0, wired down: 309660
- Compressor: 403657 pages used by compressor; 1275539261 decompressed vs 1396920751 compressed
- Swap activity is cumulative and very high: 116883981 swapins, 138651440 swapouts
- Pageins 635053714, pageouts 1458532
- Process list is invalid: the pipeline used `sort -k2 -rn`, sorting on the command-name column instead of RSS, so the "Top 20 by RSS" output only shows ~0.8–18.5 MB processes (mostly /System/Library/ paths)
- Command exited with code 0; timeout was 20s
- Correct approach would be `ps -eo pid,comm,rss | sort -k3 -rn | head -20`

## Concepts
- macOS memory_pressure
- sysctl hw.memsize
- RSS measurement
- swap in/out counters
- memory compressor
- ps sort key bug

_Importance: 3 · Confidence: 1_
