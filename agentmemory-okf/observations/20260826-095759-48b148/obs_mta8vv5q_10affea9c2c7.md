---
type: CommandRun
title: TQ model server memory check on 32 GB Mac
description: Terminal diagnostics for physical RAM, vm_stat, and the turboquant_mlx process footprint
resource: agentmemory://observation/obs_mta8vv5q_10affea9c2c7
tags: ["macOS memory diagnostics", "vm_stat", "footprint", "Metal IOAccelerator graphics memory", "turboquant_mlx", "LLM inference server", "RSS and VSZ process metrics", "commandrun"]
timestamp: 2026-08-26T15:24:43.252956+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 6
confidence: 1
---
# Summary

A macOS terminal diagnostic checked RAM and the turboquant_mlx server serving qwen3-14b-tq4 on localhost:8000. It found 32 GB physical RAM and a 22 GB process footprint with 21 GB dirty, mostly attributed to IOAccelerator graphics memory. The vm_stat-derived memory breakdown printed all zeros, so that awk aggregation is unreliable and needs correction before being used for capacity analysis.

## Facts
- sysctl -n hw.memsize reported 32.0 GB physical RAM.
- The vm_stat awk breakdown printed 0.00 GB for free/speculative, active, inactive, wired, purgeable, app-used, and app-free; the command used pages[$1]=$2, which appears to store the label instead of the numeric page count.
- lsof -nP -iTCP:8000 -sTCP:LISTEN resolved the listening process as PID 74253.
- ps showed PID 74253 with RSS 38736 and VSZ 488310576 for /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 --host 127.0.0.1 --port 8000 --metal-cache-limit-gb 4 --prompt-concurrency 1.
- footprint for PID 74253 reported a 64-bit Python process with 22 GB total footprint, Dirty 21 GB, Clean 0 B, Reclaimable 0 B, and 1115 regions.
- The largest footprint category was IOAccelerator (graphics) at 21 GB across 1115 regions, indicating most resident memory is attributed to Metal/GPU graphics.
- Other footprint regions included 138 MB Untagged, 46 MB Owned physical footprint (unmapped) (graphics), 46 MB Malloc Small, 30 MB Malloc Medium, 25 MB Malloc Large, 24 MB Malloc Tiny, 15 MB Malloc Nano, 8464 KB Malloc Large (Reusable), 5272 KB page table, 2084 KB __DATA_CONST with 32 KB clean, 2069 KB __DATA, 736 KB Stack, and 496 KB IOAccelerator.

## Concepts
- macOS memory diagnostics
- vm_stat
- footprint
- Metal IOAccelerator graphics memory
- turboquant_mlx
- LLM inference server
- RSS and VSZ process metrics

## Files
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`

_Importance: 6 · Confidence: 1_
