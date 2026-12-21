---
type: CommandRun
title: Identified Hermes agent Python process via ps
description: Process 81857 running hermes-agent bootstrap
resource: agentmemory://observation/obs_muqjjlu0_5199973fb7ee
tags: ["process inspection", "hermes-agent", "Python subprocess", "commandrun"]
timestamp: 2026-10-02T05:47:08.230499+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

A terminal ps command inspected process 81857, revealing it as the Hermes agent's embedded Python 3.14.7 runtime. The process is executing a hermes-agent bootstrap script with hermes-agent inserted into sys.path, confirming the agent runs as a local Python subprocess.

## Facts
- Process PID 81857 with parent PID 81326
- Executable is Python 3.14.7 from /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- Running hermes-agent bootstrap via -c flag with sys.path.insert for /Users/davec/.hermes/hermes-agent
- Command removes PYTHONHOME and PYTHONPATH environment variables before execution

## Concepts
- process inspection
- hermes-agent
- Python subprocess

## Files
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3`
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
