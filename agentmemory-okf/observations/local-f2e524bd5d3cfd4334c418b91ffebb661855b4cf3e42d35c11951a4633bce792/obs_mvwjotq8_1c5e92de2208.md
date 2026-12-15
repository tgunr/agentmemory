---
type: CommandRun
title: Poll long-running hermes command
description: Checking status of hermes TUI process
resource: agentmemory://observation/obs_mvwjotq8_1c5e92de2208
tags: ["conda error", "hermes TUI", "process polling", "osx-arm64", "libmamba", "commandrun"]
timestamp: 2026-10-31T15:17:31.133058+00:00
source: agentmemory
session_id: local-f2e524bd5d3cfd4334c418b91ffebb661855b4cf3e42d35c11951a4633bce792
importance: 5
confidence: 1
---
# Summary

The agent polled the status of a running hermes process. The process output shows that Conda encountered an unexpected error, suggesting a potential conflict or plugin issue within the environment where hermes is running.

## Facts
- Session ID: proc_7810d0fc1db3
- Command: cd /Users/davec && TERM=xterm-256color hermes --tui 2>&1 | tee /tmp/tui-repro.log
- PID: 32404
- Status: running (uptime 9s)
- Process output indicates a Conda unexpected error occurred during execution
- Conda environment details: osx-arm64, conda/25.11.1, solver/libmamba

## Concepts
- conda error
- hermes TUI
- process polling
- osx-arm64
- libmamba

## Files
- `/tmp/tui-repro.log`
- `/Users/davec/.netrc`

_Importance: 5 · Confidence: 1_
