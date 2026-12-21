---
type: CommandRun
title: Inspect browser_harness daemons and gateway process environment
description: Terminal diagnostic listing python -m processes and their environment variables
resource: agentmemory://observation/obs_mvjm9tar_6614b5a5abec
tags: ["browser_harness daemon", "process inspection", "environment variables", "macOS PATH", "HERMES_HOME", "virtualenv / venv", "Python 3.14", "commandrun"]
timestamp: 2026-10-22T14:08:49.225497+00:00
source: agentmemory
session_id: 20261022_090155_b317ff
importance: 5
confidence: 1
---
# Summary

A terminal diagnostic listed several running browser_harness.daemon processes and dumped environment variables for gateway-related PIDs. It confirmed the daemons run under a Hermes-managed Python 3.14 tool and share HERMES_HOME pointing to the ollama profile. The output was truncated after the first few process env dumps, so not all PIDs were fully inspected.

## Facts
- Six python3 processes running the browser_harness.daemon module with PIDs 1452, 1660, 32727, 34007, 34467, and 41731
- All daemons use the Hermes-managed Python 3.14.7 darwin-arm64 tool interpreter under /Users/davec/.hermes/tools/
- HERMES_HOME=/Users/davec/.hermes/profiles/ollama for the inspected gateway-related processes
- PYTHONPATH points into the b5798a0a474946e98f59b9e145852aa8 venv's python3.14 site-packages
- PATH includes agent-browser 0.26.0, cua-driver 0.21.0, ffmpeg 9.0.1, node 26.7.0, and ripgrep 15.2.0 tool directories
- The environment dump was truncated after PID 1660, so later PIDs were not fully inspected

## Concepts
- browser_harness daemon
- process inspection
- environment variables
- macOS PATH
- HERMES_HOME
- virtualenv / venv
- Python 3.14

_Importance: 5 · Confidence: 1_
