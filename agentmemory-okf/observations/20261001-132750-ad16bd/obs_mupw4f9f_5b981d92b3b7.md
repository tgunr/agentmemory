---
type: CommandRun
title: macOS system memory and load diagnostic
description: Checked vm_stat, top memory consumers, Ollama processes, and uptime via terminal
resource: agentmemory://observation/obs_mupw4f9f_5b981d92b3b7
tags: ["macOS memory monitoring", "vm_stat", "system load averages", "process memory analysis", "memory pressure", "commandrun"]
timestamp: 2026-10-01T18:51:28.704320+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Ran a terminal diagnostic to assess memory pressure and identify resource-heavy processes on macOS. The system is critically low on free memory (~945MB of 30GB) with high load averages (~6.5), but Ollama processes are not contributing to memory pressure. WebKit and Hermes-related processes are the primary consumers.

## Facts
- Total memory 30720.00M, used 29774.62M, free only 945.38M (encrypted swap)
- vm_stat: Pages free 4841, active 338389, inactive 325097, speculative 12354, occupied by compressor 1010541
- Top memory consumer: WebKit WebContent XPC at 0.61 GB (pid 25074)
- Hermes desktop agent at 0.50 GB (pid 81597)
- Multiple Hermes python-3.14.7 processes consuming 0.14-0.40 GB each
- Ollama processes minimal: 0.01 GB (pid 26791) and 0.02 GB (pid 26866)
- Load averages: 6.78 / 6.37 / 6.52, system up 4 days, 2 hours, 25 minutes, 4 users

## Concepts
- macOS memory monitoring
- vm_stat
- system load averages
- process memory analysis
- memory pressure

_Importance: 5 · Confidence: 1_
