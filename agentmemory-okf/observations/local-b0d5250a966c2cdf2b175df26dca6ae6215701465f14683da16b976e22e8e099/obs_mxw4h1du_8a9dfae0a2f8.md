---
type: CommandRun
title: Himalaya CLI folder subcommand not recognized
description: Terminal command attempted to list email folders using himalaya
resource: agentmemory://observation/obs_mxw4h1du_8a9dfae0a2f8
tags: ["CLI command execution", "himalaya email client", "subcommand not found", "commandrun"]
timestamp: 2026-12-20T17:30:58.242827+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list email folders using the himalaya CLI, but the 'folder' subcommand is not recognized by the installed version of himalaya. The command returned an error message showing valid usage, though the tool itself reported status ok with exit code 0.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya folder list --account default 2&>1 | head -15
- Error: unrecognized subcommand 'folder'
- Exit code: 0, status: ok, duration: 381ms
- Tool: terminal, tool_call_id: call_4574c1c7083254f31a40ddba
- Task ID: cron:4146a8cc1cca:b57c760355074883adfd4e4d996eda90

## Concepts
- CLI command execution
- himalaya email client
- subcommand not found

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
