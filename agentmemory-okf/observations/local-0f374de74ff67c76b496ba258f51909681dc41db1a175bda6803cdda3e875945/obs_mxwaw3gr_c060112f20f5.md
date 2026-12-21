---
type: CommandRun
title: himalaya folder list command rejected - unrecognized subcommand
description: Terminal command attempted to list email folders for default and gmail accounts
resource: agentmemory://observation/obs_mxwaw3gr_c060112f20f5
tags: ["himalaya CLI", "email folder listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T20:30:38.475078+00:00
source: agentmemory
session_id: local-0f374de74ff67c76b496ba258f51909681dc41db1a175bda6803cdda3e875945
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list email folders using the himalaya CLI for both default and gmail accounts. The himalaya binary does not recognize the 'folder' subcommand, returning usage errors for both attempts, though the shell pipeline itself completed successfully with exit code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya folder list --account default and --account gmail with head -20
- himalaya CLI returned "error: unrecognized subcommand 'folder'" for both accounts
- Tool execution status: ok, exit_code: 0, error_message: null, duration_ms: 222
- Task ID: cron:4146a8cc1cca:f647c211c6674ff98ea630cc0214045f

## Concepts
- himalaya CLI
- email folder listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
