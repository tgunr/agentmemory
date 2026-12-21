---
type: CommandRun
title: Surveyed Python process memory usage
description: Listed all python3 processes with RSS and command lines
resource: agentmemory://observation/obs_mtbdvlid_10534ef12669
tags: ["process memory inspection", "RSS", "ps command", "Python CLI server", "hermes_cli", "tui_gateway", "commandrun"]
timestamp: 2026-08-27T10:32:15.010734+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 2
confidence: 1
---
# Summary

The command inspected resident set size for all Python processes to identify memory-heavy components. Results show the Hermes CLI serve process dominating at 262.9 MB, followed by a 103.4 MB gateway and several TUI gateway workers near 72 MB each. This diagnostic helps assess memory footprint and detect duplicate or idle processes.

## Facts
- Largest process: python -m hermes_cli.main --profile default serve --host 127.0.0.1 --port 0 at 262.9 MB RSS
- python -m hermes_cli.main gateway run --replace --external-supervisor at 103.4 MB RSS
- Four python3.13 -m tui_gateway.entry processes at roughly 72.3, 72.2, 71.9, and 66.9 MB RSS
- A second python -m hermes_cli.main gateway run --replace --external-supervisor process at 4.6 MB RSS
- Command exited with code 0 and no errors

## Concepts
- process memory inspection
- RSS
- ps command
- Python CLI server
- hermes_cli
- tui_gateway

_Importance: 2 · Confidence: 1_
