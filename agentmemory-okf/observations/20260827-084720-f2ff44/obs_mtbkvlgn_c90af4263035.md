---
type: CommandRun
title: Checked TCP listening ports for tui_gateway PIDs and launchctl 7804
description: Ran lsof and ps to inspect ports held by PIDs 8083, 31753, 4174, 41641, and 7804
resource: agentmemory://observation/obs_mtbkvlgn_c90af4263035
tags: ["lsof port inspection", "TCP LISTEN sockets", "process debugging", "commandrun"]
timestamp: 2026-08-27T13:48:12.259540+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic terminal command to find which TCP ports are held by specific tui_gateway-related PIDs and PID 7804 (launchctl gateway). Only PID 8083 (a python3.1 hermes-agent process) appeared with detail, showing no listening sockets—just cwd and shared library file descriptors. The output truncated before revealing results for the other PIDs or port 7804.

## Facts
- Command used lsof -nP -p <PID> -iTCP -sTCP:LISTEN for PIDs 8083, 31753, 4174, 41641, then 7804
- PID 8083 is python3.1 running /Users/davec/.hermes/hermes-agent; output showed file descriptors (cwd, txt libs) but no listening TCP ports
- Other system listeners visible: rapportd on 49152/55295/55296, ControlCe on 7000/5000, mediasharer on 3689, java on 4444, redis-server on 6379, python3.1 on 5001/8787, Python on 22222, Dropshare on 34344
- Output was truncated; results for PIDs 31753, 4174, 41641, and the launchctl 7804 query were not fully visible

## Concepts
- lsof port inspection
- TCP LISTEN sockets
- process debugging

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13`

_Importance: 5 · Confidence: 1_
