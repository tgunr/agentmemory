---
type: CommandRun
title: Hermes TUI process cwd and parent chain
description: Inspected PIDs 6512, 6513, and 78188 to map TUI launch ancestry
resource: agentmemory://observation/obs_mtk2y47r_1a9113f3f91e
tags: ["process inspection", "lsof cwd", "ps parent chain", "Hermes TUI", "Node entry.js", "commandrun"]
timestamp: 2026-09-02T12:36:12.369772+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 2
confidence: 1
---
# Summary

Terminal inspection mapped the Hermes TUI processes and their launch ancestry. PID 6512 is the node TUI entry launched by the hermes --tui Python process, while PID 6513 is a TUI gateway entry. This establishes process working directories and parent relationships useful for debugging TUI or terminal backend issues.

## Facts
- PID 6513 (TUI gateway entry) working directory is /Users/davec/.hermes/hermes-agent.
- PID 6512 (TUI node entry) working directory is /Users/davec/.hermes/hermes-agent/ui-tui.
- PID 78188 (terminal backend ssh) cwd lookup produced no cwd path.
- PID 6512 has parent PID 6475; PID 6475 has parent PID 16942.
- PID 6512 runs /Users/davec/.hermes/node/bin/node --expose-gc /Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js.
- PID 6475 runs /Users/davec/.hermes/hermes-agent/venv/bin/python3 /Users/davec/.hermes/hermes-agent/venv/bin/hermes --tui.

## Concepts
- process inspection
- lsof cwd
- ps parent chain
- Hermes TUI
- Node entry.js

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 2 · Confidence: 1_
