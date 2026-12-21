---
type: CommandRun
title: himalaya envelope list rejected --folder argument
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxub3w2k_f65322ceebb7
tags: ["himalaya email CLI", "unexpected argument error", "terminal command execution", "commandrun"]
timestamp: 2026-12-19T11:01:09.788063+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 4
confidence: 1
---
# Summary

A terminal command was run to list email envelopes with himalaya using a --folder INBOX flag, but the himalaya envelope list subcommand does not accept --folder; it only accepts --account <NAME>. The command produced an error about the unexpected argument, though the shell exit code was 0 and the tool framework reported status ok.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 30 2>&1 | head -50
- Error: unexpected argument '--folder' found
- Valid usage: himalaya envelope list --account <NAME>
- Shell exit code: 0; tool duration: 898ms; status: ok
- Task ID: cron:4146a8cc1cca:33050fc5da09473fac2e564b8ba27333

## Concepts
- himalaya email CLI
- unexpected argument error
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
