---
type: CommandRun
title: himalaya envelope list rejected unsupported --folder flag
description: Terminal command execution via post_tool_call hook
resource: agentmemory://observation/obs_my3lfldn_4f267b12ec5c
tags: ["himalaya CLI", "command-line argument parsing", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T23:00:07.547267+00:00
source: agentmemory
session_id: local-affc664f25132e3ca235314869e8c167d3b46575f8d00ab8c98bc95f6007bbd5
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using himalaya CLI with a --folder INBOX argument, but the himalaya envelope list subcommand does not accept --folder. The command returned an unexpected argument error and printed usage, though the outer tool call reported success.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 30 2&>1 | tail -40
- Error: unexpected argument '--folder' found
- Usage shown: himalaya envelope list --account <NAME>
- Exit code: 0; tool status: ok; is_error: false
- Target account: default; intended folder: INBOX; page size: 30

## Concepts
- himalaya CLI
- command-line argument parsing
- email envelope listing

_Importance: 3 · Confidence: 1_
