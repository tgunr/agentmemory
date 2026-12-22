---
type: CommandRun
title: Terminal process hierarchy inspection via ps
description: Inspected parent-child relationships for PIDs 20842 and 20852 on user device
resource: agentmemory://observation/obs_mxubwegb_1c29eb0ecc29
tags: ["process hierarchy", "parent-child process", "osascript", "Python subprocess", "ps command", "commandrun"]
timestamp: 2026-12-19T11:23:19.979907+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the process tree for two PIDs. PID 20842 is an osascript/JavaScript process spawning a Hermes agent, and PID 20852 is its child Python process. This confirms the agent process hierarchy running on the user's device.

## Facts
- PID 20842 (PPID 1) is osascript running JavaScript, launching hermes with stderr_timestamp module and error log at /Users/davec/.hermes/logs/gateway.error.log
- PID 20852 (PPID 20842) is python3.14.9+20261021-darwin-arm64 running inline Python importing os, re, sys
- Command completed successfully in 62ms with exit code 0
- Task ID: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b

## Concepts
- process hierarchy
- parent-child process
- osascript
- Python subprocess
- ps command

## Files
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/bin/python3`

_Importance: 3 · Confidence: 1_
