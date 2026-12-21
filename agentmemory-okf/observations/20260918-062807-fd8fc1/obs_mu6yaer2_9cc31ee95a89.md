---
type: CommandRun
title: Checked Hermes process tree and reload code references
description: Verified the CLI server parentage and found reload-related lines in methods_session.py
resource: agentmemory://observation/obs_mu6yaer2_9cc31ee95a89
tags: ["process tree inspection", "ps command", "grep search", "Hermes agent", "TUI gateway", "auto reload", "billing route", "commandrun"]
timestamp: 2026-09-18T12:44:29.866721+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

The agent mapped the running Hermes desktop app to its CLI server process and searched tui_gateway/methods_session.py for reload logic. This identifies where auto reload and related reload behavior may be implemented for further debugging or modification.

## Facts
- PID 31130 has PPID 1 and command /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes.
- PID 31979 has PPID 31130 and command /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main --profile default serve --host 127.0.0.1 --port 0.
- The grep of tui_gateway/methods_session.py found line 645 with a docstring about rebinding a rotated-out parent id to its compression tip and resuming the original reloads the parent.
- Line 1652 defines _auto_reload(nb, p: dict, _key) -> dict.
- Line 1659 registers _billing_route with billing.auto_reload and _auto_reload, requiring threshold and top_up_amount.

## Concepts
- process tree inspection
- ps command
- grep search
- Hermes agent
- TUI gateway
- auto reload
- billing route

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`

_Importance: 4 · Confidence: 1_
