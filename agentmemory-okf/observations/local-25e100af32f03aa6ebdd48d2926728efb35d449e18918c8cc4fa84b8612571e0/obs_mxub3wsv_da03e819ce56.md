---
type: CommandRun
title: himalaya envelope list rejects --folder argument
description: Terminal command returned CLI usage error
resource: agentmemory://observation/obs_mxub3wsv_da03e819ce56
tags: ["himalaya CLI", "command-line argument validation", "commandrun"]
timestamp: 2026-12-19T11:01:10.735809+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 4
confidence: 1
---
# Summary

The agent ran himalaya to list Gmail inbox envelopes but passed --folder INBOX, which the envelope list subcommand does not accept. The CLI returned a usage error stating only --account <NAME> is valid. The process exited with code 0 despite the error output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 30 2>&1 | head -50
- Error: unexpected argument '--folder' found
- Valid usage: himalaya envelope list --account <NAME>
- Exit code 0, duration 866ms, status ok

## Concepts
- himalaya CLI
- command-line argument validation

_Importance: 4 · Confidence: 1_
