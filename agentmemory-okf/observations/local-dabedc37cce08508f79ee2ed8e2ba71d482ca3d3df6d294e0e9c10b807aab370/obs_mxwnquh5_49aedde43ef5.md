---
type: CommandRun
title: Himalaya envelope list rejected invalid 'date' argument
description: Terminal command execution returned usage error
resource: agentmemory://observation/obs_mxwnquh5_49aedde43ef5
tags: ["CLI command argument validation", "himalaya email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T02:30:28.553100+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 2
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya for date 2026-12-19, but passed 'date' as a positional argument that himalaya envelope list does not accept. The command produced a usage error ('unexpected argument date found') while the shell exit code remained 0, indicating the failure was in CLI argument parsing rather than process execution.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-19 2>&>1 | sed -n '1,40p'
- Tool: terminal, duration 198ms, task ID cron:4146a8cc1cca:fd2ecefc69df499381ac0ac32541e95d
- Error output: error: unexpected argument 'date' found — 'date' is not a valid argument for himalaya envelope list
- Shell exit code was 0 despite himalaya printing a usage error

## Concepts
- CLI command argument validation
- himalaya email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
