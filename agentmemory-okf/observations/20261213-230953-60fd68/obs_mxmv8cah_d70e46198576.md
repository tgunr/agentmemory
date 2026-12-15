---
type: CommandRun
title: Process inspection via ps command
description: Checking status and elapsed time of specific PIDs
resource: agentmemory://observation/obs_mxmv8cah_d70e46198576
tags: ["process monitoring", "ps command", "hermes_cli", "commandrun"]
timestamp: 2026-12-14T06:02:20.345535+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command via python to inspect the elapsed time and command details of two running processes. This was likely done to monitor the longevity or status of the hermes_cli gateway process.

## Facts
- PID 6168 is a python3 process running for 01:58:09
- PID 92365 is a hermes_cli.main process running for 02:00:56
- The CLI process is running with profile 'default' and command 'gateway run --quiet --idle-exit'

## Concepts
- process monitoring
- ps command
- hermes_cli

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3`

_Importance: 3 · Confidence: 1_
