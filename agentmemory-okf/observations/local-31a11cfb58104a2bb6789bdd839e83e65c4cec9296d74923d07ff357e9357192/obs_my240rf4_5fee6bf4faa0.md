---
type: CommandRun
title: Music process at 100% CPU for over 12 hours
description: Diagnostic command checked Music app logs and CPU usage on user device
resource: agentmemory://observation/obs_my240rf4_5fee6bf4faa0
tags: ["macOS log command", "process CPU monitoring", "Music app high CPU", "commandrun"]
timestamp: 2026-12-24T22:04:55.888911+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command examined the Music app's recent logs for errors or assertions and measured its CPU usage. While no matching log lines appeared, the Music process (PID 34799) is consuming 100% CPU and has been running for over 12 hours, suggesting a possible runaway or hung process.

## Facts
- Terminal command ran on user device: searched Music process logs (last 20m) for Assertion/Error lines, excluding many Apple frameworks
- No matching assertion or error log lines were found in the filtered output
- Process PID 34799 (Music) shows 100.0% CPU usage
- Music process elapsed time: 12:38:16; total CPU time: 433:58.13
- Command exit code: 0, no error

## Concepts
- macOS log command
- process CPU monitoring
- Music app high CPU

## Files
- `/tmp`

_Importance: 5 · Confidence: 1_
