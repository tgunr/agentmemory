---
type: CommandRun
title: Investigate launchd ownership of tui_gateway process 31753
description: Diagnostic trace of process tree and launch agent plists
resource: agentmemory://observation/obs_mtd7v8zn_af91dca3d641
tags: ["launchd", "launch agent", "process tree", "plist", "ProgramArguments", "macOS", "tui_gateway", "commandrun"]
timestamp: 2026-08-28T17:19:33.440725+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A diagnostic shell command traced process 31753 (tui_gateway) and found it is a child of a Node.js TUI process, not a launchd job. The two launch agent plists reference a .venv python, while the running instance uses miniconda python3.13, indicating the live process was started by the UI or manually rather than by launchd.

## Facts
- PID 31753 (tui_gateway) has PPID 31752 and runs /opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry
- Parent PID 31752 is node --expose-gc /Users/davec/.hermes/hermes-agent/ui-tui/dist/entry.js, whose PPID is 31685
- launchctl procinfo 31753 returned empty, so the process is not owned by launchd
- ai.hermes.gateway.plist ProgramArguments: .venv/bin/python -m hermes_cli.stderr_timestamp --error-log /Users/davec/.hermes/logs/gateway.error.log
- ai.hermes.gateway-ollama.plist ProgramArguments: .venv/bin/python -m hermes_cli.main --profile ollama
- The live tui_gateway process uses miniconda python3.13, not the .venv python referenced in either plist

## Concepts
- launchd
- launch agent
- process tree
- plist
- ProgramArguments
- macOS
- tui_gateway

## Files
- `~/Library/LaunchAgents/ai.hermes.gateway.plist`
- `~/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`

_Importance: 4 · Confidence: 1_
