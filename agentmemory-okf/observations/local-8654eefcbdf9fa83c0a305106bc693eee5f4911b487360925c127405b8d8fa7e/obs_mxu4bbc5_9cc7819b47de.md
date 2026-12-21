---
type: CommandRun
title: Hermes plugins, gateway daemon, and Reminders lists inspected
description: Post-tool-call diagnostic on user device
resource: agentmemory://observation/obs_mxu4bbc5_9cc7819b47de
tags: ["Hermes plugins", "launchctl daemon", "osascript Reminders", "hermes plugins list", "commandrun"]
timestamp: 2026-12-19T07:50:58.853284+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A diagnostic shell command enumerated Hermes plugins, confirmed the ai.hermes.gateway daemon is active under launchd, and listed macOS Reminders lists via AppleScript. This verifies the local Hermes tooling stack is enabled and the gateway process is reachable.

## Facts
- Command ran for 3944 ms with exit code 0 and no error
- Hermes plugins: browser-browser-use, basic, drain, nous, self-hosted, session-token, default are enabled; chronos is not enabled
- ai.hermes.gateway launchd agent is running with PID 20842
- Reminders lists via osascript: Shopping list, Hardware List, Shop, Ranch, Reminders, gCodeGen, Systems, Hermes Unfinished, CTC, Alan, Deck: CTC Business, Deck: Ranch, Costco, House, Reminders

## Concepts
- Hermes plugins
- launchctl daemon
- osascript Reminders
- hermes plugins list

## Files
- `~/.local/bin/hermes`

_Importance: 4 · Confidence: 1_
