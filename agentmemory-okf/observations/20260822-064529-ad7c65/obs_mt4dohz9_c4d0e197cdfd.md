---
type: CommandRun
title: Inspect Hermes desktop app child processes on macOS
description: ps listing of PIDs 83855, 83856, 83857, 83897 and their children
resource: agentmemory://observation/obs_mt4dohz9_c4d0e197cdfd
tags: ["macOS process inspection with ps", "Electron app process tree", "Hermes CLI profile servers", "localhost ephemeral port binding", "commandrun"]
timestamp: 2026-08-22T12:52:20.609942+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 2
confidence: 1
---
# Summary

Ran ps to trace the Hermes desktop app's process tree after inspecting specific PIDs. The output shows a single Electron main process (83855) spawning a renderer and one Python CLI server per profile on localhost with ephemeral ports, useful for understanding which background services are active.

## Facts
- Main Hermes app process is PID 83855, parent PID 1, launched Sat Aug 22 06:45:01 2026, uptime about 1:07:19.
- Electron renderer PID 18200 is a child of 83855, launched 07:07:57, uptime 44:23, command: Hermes Helper (Renderer).app/Contents/MacOS/Hermes Helper (Renderer) --type=renderer with user-data-dir=/Users/davec/Library/Application Support/Hermes and app-path .../Resources/app.asar.
- Eight Python servers, all children of 83855, launched around 07:49:46-07:50:44 on Sat Aug 22 2026: PIDs 78126 (profile develop), 78492 (ai), 78790 (cc), 79058 (ollama), 79119 (personal), 79372 (ranch), 79643 (shop), 79922 (systems).
- All servers run /Users/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main --profile <profile> serve --host 127.0.0.1 --port 0, i.e. auto-assigned ports.
- PID 83897 was included in the grep but no matching process line appeared in the output.

## Concepts
- macOS process inspection with ps
- Electron app process tree
- Hermes CLI profile servers
- localhost ephemeral port binding

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 2 · Confidence: 1_
