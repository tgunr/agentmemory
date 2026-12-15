---
type: CommandRun
title: Process tree inspection
description: Trace the parentage of the current shell and specific Python process
resource: agentmemory://observation/obs_mxnhb8z2_87bb398e4485
tags: ["process hierarchy", "ps command", "parent process ID", "hermes_cli", "commandrun"]
timestamp: 2026-12-14T16:20:27.566564+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 3
confidence: 1
---
# Summary

The user executed a shell loop to traverse the process tree upwards from the current PID. This was done to identify the parentage and execution context of the hermes_cli process.

## Facts
- Current shell PID is 50798 (/opt/homebrew/bin/bash)
- Target process PID 92365 is a Python 3.14.9 process running hermes_cli.main
- Process 92365 has been running for 12:19:03
- Process hierarchy: 50798 (bash) -> 92365 (python3) -> 92360 (osascript) -> 1 (launchd)

## Concepts
- process hierarchy
- ps command
- parent process ID
- hermes_cli

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3`

_Importance: 3 · Confidence: 1_
