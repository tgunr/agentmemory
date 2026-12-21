---
type: CommandRun
title: Top 8 processes by memory usage (RSS)
description: Terminal process-memory listing on macOS, exit code 0
resource: agentmemory://observation/obs_mtbdvk29_45af08bb8bf3
tags: ["process memory usage", "RSS (resident set size)", "ps/awk/sort pipeline", "macOS", "commandrun"]
timestamp: 2026-08-27T10:32:13.133093+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 2
confidence: 1
---
# Summary

Ran a process-memory listing command that returned the eight largest processes by resident set size. Python processes dominate memory usage, led by a 1.88 GB python process, which is relevant for diagnosing high memory consumption.

## Facts
- Top process by RSS: PID 88060, python, 1882.3 MB.
- Hermes (PID 80586) uses 360.2 MB; python3.13 (PID 50694) uses 314.6 MB.
- python (PID 81021) uses 263.0 MB; Neo (PID 82687) uses 242.8 MB; corespotlightd (PID 660) uses 206.1 MB; Neo (PID 82649) uses 202.0 MB; Finder (PID 89376) uses 167.6 MB.
- Command pipeline: ps -A -o pid,rss,comm -c, awk reorders columns, sort -rn by RSS, head -8, then awk formats PID, RSS/1024 as MB, and process name.

## Concepts
- process memory usage
- RSS (resident set size)
- ps/awk/sort pipeline
- macOS

_Importance: 2 · Confidence: 1_
