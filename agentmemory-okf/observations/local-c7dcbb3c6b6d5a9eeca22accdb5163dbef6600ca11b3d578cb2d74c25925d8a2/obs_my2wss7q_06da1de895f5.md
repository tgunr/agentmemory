---
type: CommandRun
title: Himalaya envelope list command rejected unsupported -o flag
description: Terminal command attempted JSON output but flag not recognized by CLI
resource: agentmemory://observation/obs_my2wss7q_06da1de895f5
tags: ["CLI command execution", "himalaya email client", "command-line argument parsing error", "commandrun"]
timestamp: 2026-12-25T11:30:32.534504+00:00
source: agentmemory
session_id: local-c7dcbb3c6b6d5a9eeca22accdb5163dbef6600ca11b3d578cb2d74c25925d8a2
importance: 2
confidence: 1
---
# Summary

A terminal command was run to list envelopes using the himalaya CLI with the -o json flag, but the envelope list subcommand does not support that argument, producing a usage error. The command wrapper reported success (exit_code 0, status ok) even though the underlying CLI failed.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope list --account default --page-size 100 -o json 2>&1 | head -c 600
- CLI error: "error: unexpected argument '-o' found" with usage hint
- Tool wrapper status: ok, is_error: false, exit_code: 0 despite CLI error
- Duration: 345ms; task_id: cron:4146a8cc1cca:2bf0010aeb07456780498bed584d42d0

## Concepts
- CLI command execution
- himalaya email client
- command-line argument parsing error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
