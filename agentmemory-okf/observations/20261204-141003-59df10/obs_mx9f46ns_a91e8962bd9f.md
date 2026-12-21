---
type: Observation
title: python-examine skill loaded for macOS Python memory inspection
description: Skill snapshot: classify Python processes by real RSS on macOS, avoiding misleading ps output
resource: agentmemory://observation/obs_mx9f46ns_a91e8962bd9f
tags: ["macOS process memory inspection", "ps RSS and full command line args", "Python process classification", "TurboQuant-MLX model server", "Hermes gateway / MCP stdio watchdogs", "awk pipeline filtering", "observation"]
timestamp: 2026-12-04T20:10:12.280727+00:00
source: agentmemory
session_id: 20261204_141003_59df10
importance: 4
confidence: 1
---
# Summary

The agent loaded the python-examine skill to get a reliable way to audit Python process memory on macOS. The skill warns that naive ps flags mislead and provides a full-args ps/awk recipe plus a Python classifier for categorizing and summing memory by process signature. This matters because it distinguishes the large TurboQuant-MLX model server from many tiny MCP watchdog processes.

## Facts
- Skill name is python-examine, version 1, author hermes, license MIT, tags: macos, processes, memory, python, monitoring; related skill: macos-process-control.
- ps -A -o pid,rss,comm -r sorts by CPU, not memory, so it is wrong for top-memory questions.
- ps -o comm truncates to basename (e.g. python / python3.13), hiding real workload; must use full args instead.
- ps RSS is in KB; divide by 1024 for MB.
- Hermes fanout includes many mcp_stdio_watchdog children (~1.2 MB each) under gateway/session parents; 168 procs aggregate to roughly 233 MB, so report the aggregate not each PID.
- A 1.8 GB TurboQuant model server appears as just "python" without full args.
- Recipe uses ps -A -o pid,rss,args piped through awk to filter lines containing python and sort -rn | head -15, printing rss/1024, pid, and full command line.
- Python one-shot classifier parses ps output lines with split(None,2), skips rows with fewer than 3 fields or non-integer pid/rss, filters "python" in the command line, and totals RSS; signatures include turboquant_mlx.serve (model server), tui_gateway.entry (agent runtime), slash_worker, hermes serve, mcp_stdio_watchdog, and uvicorn/dev servers.

## Concepts
- macOS process memory inspection
- ps RSS and full command line args
- Python process classification
- TurboQuant-MLX model server
- Hermes gateway / MCP stdio watchdogs
- awk pipeline filtering

_Importance: 4 · Confidence: 1_
