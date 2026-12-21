---
type: FileRead
title: Loaded "python-examine" skill for macOS Python RSS process auditing
description: skill_view returned full guidance on snapshotting and classifying Python processes by real RSS on macOS
resource: agentmemory://observation/obs_mx9d80su_dcce35ee4b36
tags: ["macOS process memory auditing", "python RSS classification", "ps args vs comm", "TurboQuant-MLX model server", "Hermes gateway process sprawl", "mcp_stdio_watchdog aggregation", "macOS 进程内存分析", "fileread"]
timestamp: 2026-12-04T19:17:12.078994+00:00
source: agentmemory
session_id: 20261204_131702_e56544
importance: 4
confidence: 1
---
# Summary

The agent viewed the "python-examine" skill, which defines how to correctly identify and classify macOS Python processes by resident memory. It documents why naive `ps` usage misleads (CPU sorting, truncated `comm`, KB units, Hermes watchdog fanout) and provides awk/Python recipes plus known process signatures for TurboQuant-MLX, Hermes gateway, slash workers, and MCP watchdogs. This is relevant to any memory-audit or "what's using all the RAM" investigation on the Mac dev box.

## Facts
- Skill name: python-examine; description: "Snapshot & classify python processes by real RSS on macOS."
- Tags: macos, processes, memory, python, monitoring; related_skills: macos-process-control; version 1; author hermes; license MIT.
- Tool call status ok, duration_ms 507, no error.
- Use cases: finding top memory-hog processes, auditing Python processes, auditing local inference servers (TurboQuant-MLX), Hermes gateway/service sprawl, stray uvicorn/dev servers.
- Gotcha: `ps -A -o pid,rss,comm -r` sorts by CPU, not memory — do not use it for memory questions.
- Gotcha: `comm` truncates to basename (shows only `python`/`python3.13`); always use `args` (full command line) to identify the 1.8 GB TurboQuant model server.
- Gotcha: `ps` RSS is in KB; divide by 1024 for MB.
- Gotcha: Hermes fanout is many tiny `mcp_stdio_watchdog` children (~1.2 MB each) under multiple gateway/session parent PIDs; aggregate them (example: 168 procs ≈ 233 MB) instead of reporting each PID.
- Recipe: `ps -A -o pid,rss,args | awk 'NR>1{...if (line ~ /python/) printf ... rss/1024...}' | sort -rn | head -15`; do not pre-filter before the awk since awk already filters.
- Recipe (Python one-shot): run `ps -A -o pid,rss,args`, parse pid/rss/args, filter lines containing "python", sum total RSS, and classify by signature substring.
- Classification signatures: "turboquant_mlx.serve" = TurboQuant-MLX model server (the big one); "tui_gateway.entry" = agent runtime; "slash_worker" = slash command worker; "hermes serve" = hermes desktop serve / hermes_cli serve; "mcp_stdio_watchdog" = MCP server watchdogs (aggregate).
- Output was truncated mid-way through the remaining classification signatures.

## Concepts
- macOS process memory auditing
- python RSS classification
- ps args vs comm
- TurboQuant-MLX model server
- Hermes gateway process sprawl
- mcp_stdio_watchdog aggregation
- macOS 进程内存分析

## Files
- `python-examine`

_Importance: 4 · Confidence: 1_
