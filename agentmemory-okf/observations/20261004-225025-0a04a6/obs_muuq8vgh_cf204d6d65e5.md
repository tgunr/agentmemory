---
type: CommandRun
title: Hermes agent start failed due to Python environment conflict
description: Bootstrap script exited before binding; WebUI and Hermes Agent cannot share venv
resource: agentmemory://observation/obs_muuq8vgh_cf204d6d65e5
tags: ["Python virtualenv", "Hermes agent", "WebUI dependencies", "HERMES_WEBUI_PYTHON environment variable", "commandrun"]
timestamp: 2026-10-05T04:05:49.503254+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The Hermes agent startup script failed because the Python virtualenv at /Users/davec/.hermes/hermes-agent/venv/bin/python3 could not simultaneously import WebUI dependencies and Hermes Agent. The bootstrap process exited before binding after 4 seconds. The error instructs to set HERMES_WEBUI_PYTHON to the Hermes Agent venv Python or install WebUI requirements into that environment.

## Facts
- Command: /tmp/hermes-try-start.sh /Users/davec/.hermes/hermes-agent/venv/bin/python3 agentvenv
- Process EXITED before binding after 4s
- Bootstrap error: Python environment cannot import both WebUI dependencies and Hermes Agent
- Suggested fix: set HERMES_WEBUI_PYTHON to Hermes Agent venv Python or install WebUI requirements into that environment
- Exit code: 1

## Concepts
- Python virtualenv
- Hermes agent
- WebUI dependencies
- HERMES_WEBUI_PYTHON environment variable

## Files
- `/tmp/hermes-try-start.sh`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python3`

_Importance: 5 · Confidence: 1_
