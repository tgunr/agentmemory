---
type: CommandRun
title: himalaya envelope list rejected unknown -o flag
description: Terminal command attempted JSON output formatting unsupported by himalaya CLI
resource: agentmemory://observation/obs_mxzp21mw_282623a43fb7
tags: ["CLI flag validation", "himalaya email client", "shell pipeline exit codes", "commandrun"]
timestamp: 2026-12-23T05:30:29.192498+00:00
source: agentmemory
session_id: local-8702d3fcb02bb9954495a9b10df2e55837f0b444c195d2933ac0a034f126532c
importance: 3
confidence: 1
---
# Summary

The agent ran a himalaya command to list email envelopes with JSON output, but himalaya does not accept the -o flag, producing an application-level error. The surrounding shell pipeline still returned exit code 0 because tail processed the error stream successfully, masking the CLI failure from the caller.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 -o json 2>&1 | tail -c 200
- Himalaya error: unexpected argument '-o' found; usage hints at --help
- Shell pipeline exit code was 0 because tail succeeded despite himalaya failure
- Command duration: 212 ms; task_id: cron:4146a8cc1cca:c1a2d891cf0243e4b499991bbe53833d

## Concepts
- CLI flag validation
- himalaya email client
- shell pipeline exit codes

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
