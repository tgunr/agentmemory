---
type: CommandRun
title: Check whether PID 14667 is a Llama launchd job or app
description: Inspected launchctl, app bundle, and llama CLI options
resource: agentmemory://observation/obs_msakxxkq_202f1edf595c
tags: ["launchd", "Llama app", "macOS process management", "commandrun"]
timestamp: 2026-08-01T16:22:32.752234+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 4
confidence: 1
---
# Summary

The process is running as the Llama macOS application rather than a standalone launchd service. The app bundle contains its Llama executable, and the Homebrew llama CLI does not expose a direct restart or stop command.

## Facts
- launchctl list shows PID 14667 with label application.app.llama.Llama.583318199.583318204 and status 0
- /Applications/Llama.app/Contents/MacOS/ contains executable named Llama
- /opt/homebrew/bin/llama --help has no restart, reload, kill, or stop option

## Concepts
- launchd
- Llama app
- macOS process management

## Files
- `/Applications/Llama.app/Contents/MacOS/Llama`
- `/opt/homebrew/bin/llama`

_Importance: 4 · Confidence: 1_
