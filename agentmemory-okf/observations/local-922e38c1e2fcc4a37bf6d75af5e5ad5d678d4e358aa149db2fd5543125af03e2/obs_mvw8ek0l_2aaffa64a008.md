---
type: CommandRun
title: Inspect running gateway processes
description: Checking for active hermes-agent/gateway processes via ps
resource: agentmemory://observation/obs_mvw8ek0l_2aaffa64a008
tags: ["process monitoring", "hermes-agent", "python runtime", "commandrun"]
timestamp: 2026-10-31T10:01:36.210710+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

The user executed a python one-liner to filter running processes for 'gateway' and 'run' keywords. This identifies the active hermes-agent environment and its supporting python processes.

## Facts
- Process PID 16605 is running osascript calling hermes-agent binaries
- Process PID 16893 is a python3 instance in /Users/davec/.hermes/tools/python-3.14.9...
- Process PID 17969 is a python3 instance in /Users/davec/.hermes/tools/python-3.14.9...

## Concepts
- process monitoring
- hermes-agent
- python runtime

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3`

_Importance: 3 · Confidence: 1_
