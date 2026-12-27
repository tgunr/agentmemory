---
type: CommandRun
title: Inspected Hermes child process file descriptors via lsof
description: Ran lsof -nP -p 20237 -iTCP -sTCP:LISTEN to find listening port; output truncated before TCP entries
resource: agentmemory://observation/obs_muwfy8x0_10d1c17364a4
tags: ["process inspection", "lsof", "port discovery", "Hermes serve child process", "commandrun"]
timestamp: 2026-10-06T08:53:09.919755+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

Ran an lsof command against PID 20237 (the Hermes serve child process) to identify which TCP port it listens on. The output showed the process's open files and loaded libraries but was truncated before any TCP LISTEN entries could be observed, so the listening port was not determined from this attempt.

## Facts
- PID 20237 is a python3.1 process owned by user "davec"
- Python binary at /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3.14
- Virtual environment at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv
- lsof output was truncated; TCP LISTEN socket information not visible in captured output
- Command executed: subprocess.run(['lsof','-nP','-p','20237','-iTCP','-sTCP:LISTEN'])

## Concepts
- process inspection
- lsof
- port discovery
- Hermes serve child process

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3.14`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/19ec23bd331c4f55a444aa2ba4fad79b/venv`

_Importance: 3 · Confidence: 1_
