---
type: CommandRun
title: Process details for six relevant PIDs
description: Inspected running hermes and tui_gateway processes
resource: agentmemory://observation/obs_mtbkvk9g_1b0da7f9384c
tags: ["process inspection", "tui_gateway", "hermes agent", "slash_worker", "session management", "commandrun"]
timestamp: 2026-08-27T13:48:10.705503+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 3
confidence: 1
---
# Summary

Ran a ps loop to inspect six PIDs. Found one hermes gateway agent process, four tui_gateway.entry instances across different TTYs, and one tui_gateway.slash_worker child of PID 4174 tied to a specific session key and model.

## Facts
- PID 7804 is the hermes gateway agent (hermes_cli.main gateway run --replace --external-supervisor), PPID 1, running 01:14 as davec
- PIDs 8083, 31753, 4174, and 41641 are tui_gateway.entry processes running under miniconda python3.13, elapsed times up to 01-19:44:26
- PID 25733 is tui_gateway.slash_worker with session-key 20260826_043818_5826f5 and model z-ai/glm-5.2:free, PPID 4174
- All processes belong to user davec; command exit code was 0

## Concepts
- process inspection
- tui_gateway
- hermes agent
- slash_worker
- session management

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`

_Importance: 3 · Confidence: 1_
