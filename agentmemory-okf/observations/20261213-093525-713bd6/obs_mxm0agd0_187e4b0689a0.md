---
type: CommandRun
title: Environment inspection for hermes and python
description: Checking PATH, binaries, and package availability
resource: agentmemory://observation/obs_mxm0agd0_187e4b0689a0
tags: ["environment path", "binary resolution", "python venv", "hermes-agent", "commandrun"]
timestamp: 2026-12-13T15:36:10.836549+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 4
confidence: 1
---
# Summary

The user attempted to diagnose the environment by checking the locations of hermes and python3 binaries. The command revealed a complex PATH with multiple hermes installations and identified that the expected hermes-agent package could not be inspected via pip in the current venv.

## Facts
- Multiple hermes binaries found in .hermes directories and .local/bin
- Python 3.14.9 is the primary version identified via hermes
- pip show hermes-agent failed because no module named pip was found in the specific venv
- launchctl list returned no matching hermes jobs

## Concepts
- environment path
- binary resolution
- python venv
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.local/bin/hermes`
- `/Users/davec/.pyenv/versions/3.13.2/bin/python3`

_Importance: 4 · Confidence: 1_
