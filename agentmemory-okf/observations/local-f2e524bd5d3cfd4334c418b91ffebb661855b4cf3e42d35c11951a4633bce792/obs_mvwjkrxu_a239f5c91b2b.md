---
type: CommandRun
title: Inspect TUI node process sockets and parent chain
description: Diagnosing hermes-agent TUI process connections and backend
resource: agentmemory://observation/obs_mvwjkrxu_a239f5c91b2b
tags: ["lsof socket inspection", "process parent chain", "hermes-agent TUI", "Node.js process debugging", "localhost TCP connection", "Python backend detection", "commandrun"]
timestamp: 2026-10-31T15:14:22.189938+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 3
confidence: 1
---
# Summary

The agent investigated the hermes-agent TUI by mapping PID 19569's open sockets and process ancestry. It confirmed the TUI is a Node.js entry script (ui-tui/dist/entry.js) communicating over a localhost TCP connection on port 51613 to port 50346, and that the associated Python backend runs from the hermes-agent directory. No standalone serve daemon was identified, suggesting the backend is launched inline or embedded.

## Facts
- PID 19569 is a node process (node-26.12.1-darwin-arm64) running /Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js with --expose-gc
- PID 19569 has parent PID 19546
- It holds one established TCP connection: 127.0.0.1:51613 -> 127.0.0.1:50346
- pgrep for "serve" matched only system daemons plus a python3 -I process (PID 11939) using python-3.14.9+202****1021-darwin-arm64 with sys.path including /Users/davec/.hermes/hermes-agent
- The python process pops PYTHONHOME and PYTHONPATH and runs inline code importing os, re, sys, contextlib, hashlib, io, pathlib, shutil, subprocess
- No dedicated "serve" process for the TUI backend was found; exit code 0

## Concepts
- lsof socket inspection
- process parent chain
- hermes-agent TUI
- Node.js process debugging
- localhost TCP connection
- Python backend detection

## Files
- `/Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
