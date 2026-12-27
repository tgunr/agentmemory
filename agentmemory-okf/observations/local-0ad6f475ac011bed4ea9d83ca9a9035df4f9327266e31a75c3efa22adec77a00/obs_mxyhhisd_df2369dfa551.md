---
type: CommandRun
title: Listed running Hermes gateway, desktop, and serve processes
description: Read-only process inspection on macOS returned exit code 0
resource: agentmemory://observation/obs_mxyhhisd_df2369dfa551
tags: ["process inspection", "Hermes agent", "macOS desktop app", "Python subprocess isolation", "gateway logging", "commandrun"]
timestamp: 2026-12-22T09:10:48.157691+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

A read-only terminal command inspected running processes matching Hermes gateway, desktop, or serve. It found the macOS Hermes desktop app with helper processes, an osascript launcher for a Hermes stderr timestamp module pointing at the gateway error log, and two Python helper invocations that cleared PYTHONHOME and PYTHONPATH. The command succeeded, but output lines were truncated to 260 characters, so some arguments were not visible.

## Facts
- The terminal command ran ps with grep for Hermes gateway, desktop, or serve processes and returned exit_code 0 with no error after 127 ms.
- PID 21476 with elapsed time 02-09:44:25 runs an osascript JavaScript launcher that invokes /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes --run-module hermes_cli.stderr_timestamp and uses /Users/davec/.hermes/logs/gateway.error.log as the error log.
- PIDs 24899 and 29161 with elapsed times 02-09:44:09 and 02-09:43:26 run /Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3 -I -c with code that pops PYTHONHOME and PYTHONPATH then imports contextlib, hashlib, io, pathlib, shutil, and subprocess.
- The macOS Hermes desktop app was found at /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app with main process PID 93083 elapsed 09:34, a GPU helper PID 93096, a network utility helper PID 93097, and a renderer helper PID 93227 with elapsed times around 09:33 and 09:32.
- Some helper processes use /Users/davec/Library/Application Support/Hermes as user-data-dir, and output lines were truncated to the first 260 characters so some arguments were not visible.

## Concepts
- process inspection
- Hermes agent
- macOS desktop app
- Python subprocess isolation
- gateway logging

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Frameworks/Hermes Helper.app/Contents/MacOS/Hermes Helper`
- `/Users/davec/Library/Application Support/Hermes`

_Importance: 2 · Confidence: 1_
