---
type: CommandRun
title: Process tree, config mtime, and TERMINAL_CWD env inspection
description: Diagnostic command examining Hermes TUI process hierarchy around PIDs 6475/6512/6513
resource: agentmemory://observation/obs_mtk37hfo_c66ceda7e5a5
tags: ["process tree inspection", "ps -o pid,ppid,lstart,command", "ps eww environment dump", "TERMINAL_CWD environment variable", "file modification time check (stat)", "Hermes TUI architecture (node UI -> tui_gateway python)", "troubleshooting / diagnostic debugging", "commandrun"]
timestamp: 2026-09-02T12:43:29.410080+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 4
confidence: 1
---
# Summary

This diagnostic command mapped the Hermes TUI process hierarchy with start times, checked when ~/.hermes/config.yaml was last modified, and dumped the TERMINAL_CWD/PWD environment of the node UI process. It establishes that the node process's TERMINAL_CWD points at /Users/davec while its shell PWD is /Users/davec/.hermes/hermes-agent, and that config.yaml was modified after the TUI session began — likely evidence in a debugging investigation of why terminal cwd or config changes were not picked up.

## Facts
- PID 16942 (-zsh) started Sat Aug 29 09:12:43 2026; PID 6475 is its child, started Wed Sep 2 07:03:31 2026
- PID 6475 = /Users/davec/.hermes/hermes-agent/venv/bin/python3 /Users/davec/.hermes/hermes-agent/venv/bin/hermes --tui (PPID 16942)
- PID 6512 = /Users/davec/.hermes/node/bin/node --expose-gc /Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js (PPID 6475), started Sep 2 07:03:32 2026
- PID 6513 = venv/bin/python3 -m tui_gateway.entry (PPID 6512), started Sep 2 07:03:32 2026
- Process chain: -zsh (16942) -> hermes --tui (6475) -> node UI entry (6512) -> python tui_gateway.entry (6513)
- ~/.hermes/config.yaml mtime is Sep 2 07:31:40 2026, i.e. ~28 minutes after the TUI processes started
- Node process 6512 environment contains PWD=/Users/davec/.hermes/hermes-agent and TERMINAL_CWD=/Users/davec
- Command exited with code 0

## Concepts
- process tree inspection
- ps -o pid,ppid,lstart,command
- ps eww environment dump
- TERMINAL_CWD environment variable
- file modification time check (stat)
- Hermes TUI architecture (node UI -> tui_gateway python)
- troubleshooting / diagnostic debugging

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/hermes-agent/venv/bin/hermes`
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python3`

_Importance: 4 · Confidence: 1_
