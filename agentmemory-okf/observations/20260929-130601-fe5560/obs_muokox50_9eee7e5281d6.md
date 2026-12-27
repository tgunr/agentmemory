---
type: CommandRun
title: Hermes agent test environment activation verified
description: Post-tool-call execution located venv python binaries and ran activate script
resource: agentmemory://observation/obs_muokox50_9eee7e5281d6
tags: ["Python virtual environment activation", "Hermes agent testenv", "uv.lock hash verification", "pm dependency management", "commandrun"]
timestamp: 2026-09-30T20:43:43.426355+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The execute_code tool ran a shell script to locate the activated test environment Python for the Hermes agent project. It discovered two Python binaries and executed the activate script, confirming that agent-browser, cua-driver, and tools plus dependencies were installed and hash-verified via pm and uv.lock. The TEST_PY variable remained unset after activation.

## Facts
- Directory: /Users/davec/.hermes/hermes-agent
- Found python at .venv/bin/python and venv/bin/python
- ./activate output confirmed agent-browser and cua-driver installed
- Tools + dependencies installed, hash-verified via pm + uv.lock
- TEST_PY environment variable was empty
- Exit code 0, command succeeded in 2.97 seconds

## Concepts
- Python virtual environment activation
- Hermes agent testenv
- uv.lock hash verification
- pm dependency management

## Files
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/.hermes/hermes-agent/activate`

_Importance: 5 · Confidence: 1_
