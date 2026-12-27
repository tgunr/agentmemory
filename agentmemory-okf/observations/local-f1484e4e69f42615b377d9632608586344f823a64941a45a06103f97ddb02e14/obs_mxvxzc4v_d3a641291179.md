---
type: CommandRun
title: Process tree inspection of Hermes agent via ps
description: execute_code ran ps -ww to inspect PIDs 21476, 24899, 29161
resource: agentmemory://observation/obs_mxvxzc4v_d3a641291179
tags: ["process hierarchy inspection", "ps command", "Hermes agent", "macOS osascript", "commandrun"]
timestamp: 2026-12-20T14:29:14.670777+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 4
confidence: 1
---
# Summary

Diagnostic ps commands inspected three processes to reveal the Hermes agent process hierarchy. The top-level osascript launches the Hermes gateway, which spawns a python3 agent process that in turn spawns another python3 child process running closure repair logic. This shows how the Hermes tooling self-launches and manages subprocesses on macOS.

## Facts
- PID 21476 (PPID 1) is osascript -l JavaScript launching the Hermes gateway via /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- PID 24899 (PPID 21476) is a python3 -I -c process running Hermes agent closure repair code from /Users/davec/.hermes/hermes-agent
- PID 29161 (PPID 24899) is a child python3 process running similar Hermes closure repair logic
- Process chain: osascript (21476) → python3 (24899) → python3 (29161), all under user davec on macOS
- Command output captured 1799 bytes, exit code 0, kernel session reused with execution_count 60

## Concepts
- process hierarchy inspection
- ps command
- Hermes agent
- macOS osascript

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
