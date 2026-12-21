---
type: CommandRun
title: Inspect hermes gateway process tree and listening TCP ports
description: ps and lsof used to identify the running hermes gateway supervisor chain
resource: agentmemory://observation/obs_muwfxabk_2cb0f18e4c5c
tags: ["hermes gateway", "process tree inspection", "lsof listening ports", "external supervisor", "python module bootstrap", "日志重定向", "commandrun"]
timestamp: 2026-10-06T08:52:25.086114+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 4
confidence: 1
---
# Summary

Ran a diagnostic ps/lsof query to map the hermes gateway process tree on macOS. The chain is osascript wrapper (27398) to python3.14.7 bootstrap running the stderr_timestamp module (27745) to the actual gateway process with --external-supervisor (28691). None of these three PIDs own a listening port, so the gateway's exposed ports must be held by other python processes (5001, 54906, 57588, and *:5002).

## Facts
- PID 27398 (PPID 1, started Sat Oct 3 07:50:27 2026) is an osascript-JavaScript wrapper that runs the hermes CLI with --run-module hermes_cli.stderr_timestamp --error-log /Users/davec/.hermes/logs/gateway.error.log, launching "hermes gateway run --external-supervisor" and redirecting stdout to /Users/davec/.hermes/logs/gateway.log and stderr to gateway.error.log
- PID 27745 (PPID 27398, started 07:50:38) is the python3.14.7 runtime at /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 running the -I -c bootstrap that inserts /Users/davec/.hermes/hermes-agent on sys.path, sets HERMES_HOME, imports hermes_bootstrap, and dispatches --run-module via runpy.run_module (stderr_timestamp module)
- PID 28691 (PPID 27745, started 07:50:50) is the same python3.14.7 bootstrap but running "gateway run --external-supervisor" directly
- The launcher bootstrap strips PYTHONHOME/PYTHONPATH, supports --print-runtime-command (via hermes_cli._launchers.print_runtime_command) and --run-module, then falls back to hermes_cli.main:main
- Listening TCP sockets: PID 20237 on 127.0.0.1:54906, PID 27379 on 127.0.0.1:5001, PID 72797 on 127.0.0.1:57588, PID 73981 on *:5002
- PIDs 27398, 27745, 28691 do not hold any listening TCP sockets; lsof matched only other python3.1 processes
- Command exited 0

## Concepts
- hermes gateway
- process tree inspection
- lsof listening ports
- external supervisor
- python module bootstrap
- 日志重定向

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/logs/gateway.log`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 4 · Confidence: 1_
