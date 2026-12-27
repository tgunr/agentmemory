---
type: CommandRun
title: Inspect Python interpreters and yaml availability
description: Checked three venvs for executable, prefix, sys.path, and yaml import
resource: agentmemory://observation/obs_muupqve2_b24d5a444689
tags: ["Python venv", "editable install", "sys.path", "commandrun"]
timestamp: 2026-10-05T03:51:49.607214+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

Inspected three Python venvs to confirm interpreter versions, site-packages layout, and that the yaml module imports cleanly in each environment. The hermes-agent venv uses a newer editable install (0.21.5) than the generic .venv (0.20.0).

## Facts
- /Users/davec/.venv/bin/python3 is Python 3.13.2 with editable hermes_agent 0.20.0 and yaml importable
- /Users/davec/.hermes/hermes-agent/venv/bin/python3 is Python 3.11 with editable hermes_agent 0.21.5 and yaml importable
- /Users/davec/hermes-webui/.venv/bin/python3 is Python 3.11.11 (uv-managed) and yaml importable
- All three interpreters resolve yaml without PYTHONPATH set

## Concepts
- Python venv
- editable install
- sys.path

## Files
- `/Users/davec/.venv/bin/python3`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python3`
- `/Users/davec/hermes-webui/.venv/bin/python3`

_Importance: 3 · Confidence: 1_
