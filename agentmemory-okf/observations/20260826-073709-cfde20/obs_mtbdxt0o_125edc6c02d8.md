---
type: Observation
title: Create python-examine skill
description: New macOS skill for Python process memory auditing
resource: agentmemory://observation/obs_mtbdxt0o_125edc6c02d8
tags: ["process memory auditing", "macOS process management", "RSS (Resident Set Size)", "Python process classification", "macOS shell utilities", "observation"]
timestamp: 2026-08-27T10:33:58.050272+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 5
confidence: 1
---
# Summary

A new skill 'python-examine' was created to help the agent audit Python process memory usage on macOS. It includes specific logic to distinguish between heavy model servers (TurboQuant) and essential agent components (Hermes) to prevent accidental termination of the runtime.

## Facts
- Skill name: python-examine
- Category: macos
- Purpose: Snapshot and classify Python processes by real RSS on macOS
- Avoids `ps -r` (CPU-centric) and `ps -o comm` (truncates process info)
- Uses `ps -A -o pid,rss,args` to identify specific models like TurboQuant-MLX
- Provides recipes for shell-based and Python-based process aggregation
- Identifies specific critical processes: turboquant_mlx.serve, hermes serve, tui_gateway.entry, mcp_stdio_watchdog

## Concepts
- process memory auditing
- macOS process management
- RSS (Resident Set Size)
- Python process classification
- macOS shell utilities

## Files
- `/Users/davec/.hermes/skills/macos/python-examine/SKILL.md`

_Importance: 5 · Confidence: 1_
