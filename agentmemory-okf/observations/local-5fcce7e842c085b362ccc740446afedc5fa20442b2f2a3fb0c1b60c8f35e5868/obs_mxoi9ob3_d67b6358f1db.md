---
type: CommandRun
title: Inspect system logs for LaunchControl crash
description: Analyzing SIGSEGV error in LaunchControl.GUI
resource: agentmemory://observation/obs_mxoi9ob3_d67b6358f1db
tags: ["SIGSEGV", "XPC connection", "launchd", "Segmentation fault", "macOS system logs", "commandrun"]
timestamp: 2026-12-15T09:34:59.919894+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 6
confidence: 1
---
# Summary

The user executed a terminal command to filter system logs for LaunchControl activity. The logs reveal that the application crashed with a SIGSEGV shortly after an XPC connection activation failure due to permission issues.

## Facts
- LaunchControl[81954] exited due to SIGSEGV (Segmentation Fault)
- Error occurred at 2026-12-15 03:32:43.219
- launchd failed activation of com.soma-zone.LaunchControl.GUI with "Operation not permitted"
- The process ran for 1123ms before crashing

## Concepts
- SIGSEGV
- XPC connection
- launchd
- Segmentation fault
- macOS system logs

_Importance: 6 · Confidence: 1_
