---
type: discovery
title: Viewed python-examine skill documentation
description: macOS Python process memory monitoring skill by hermes
resource: agentmemory://observation/obs_mx9gfagj_d035db340905
tags: ["macOS process monitoring", "Python RSS memory examination", "ps command pitfalls", "discovery"]
timestamp: 2026-12-04T20:46:50.035527+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 3
confidence: 1
---
# Summary

The agent retrieved the python-examine skill definition, which documents macOS recipes for finding memory-hogging Python processes. It warns that naive ps flags mislead (sort by CPU, truncated command names, RSS in KB) and provides both an awk one-liner and a Python classifier for grouping processes by signature such as TurboQuant-MLX, Hermes gateway, and watchdogs.

## Facts
- Skill name: python-examine, version 1, author: hermes, license: MIT
- Tags: macos, processes, memory, python, monitoring; related skill: macos-process-control
- Purpose: Snapshot & classify Python processes by real RSS on macOS using full command-line args
- ps -r sorts by CPU not memory; -comm truncates basename; RSS from ps is in KB (divide by 1024 for MB)
- Hermes mcp_stdio_watchdog children are ~1.2 MB each; aggregated across ~168 procs ≈ 233 MB
- Bash recipe: ps -A -o pid,rss,args | awk filter python | sort -rn | head -15
- Python one-shot classifies by signature: turboquant_mlx.serve, tui_gateway.entry, slash_worker, hermes serve, mcp_stdio_watchdog, uvicorn

## Concepts
- macOS process monitoring
- Python RSS memory examination
- ps command pitfalls

_Importance: 3 · Confidence: 1_
