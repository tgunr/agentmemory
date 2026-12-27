---
type: CommandRun
title: Himalaya envelope list fails with unsupported --folder flag
description: Terminal command execution for Gmail Junk folder listing
resource: agentmemory://observation/obs_mxzkrs7a_70cb97248605
tags: ["himalaya CLI", "email envelope listing", "command line argument error", "commandrun"]
timestamp: 2026-12-23T03:30:31.942613+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list Gmail Junk folder envelopes using himalaya with a --folder flag, but the himalaya envelope list subcommand does not support --folder. The command failed with "unexpected argument '--folder' found" and the correct usage is himalaya envelope list --account <NAME>.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder Junk --page-size 10 2&>1 | head -40
- Tool: terminal, task_id: cron:4146a8cc1cca:41e1741f5aa54a09833835770ddfee6a
- Error: unexpected argument '--folder' found - himalaya envelope list does not support --folder flag
- Correct usage: himalaya envelope list --account <NAME>
- Exit code: 0 (shell pipe), overall status: ok

## Concepts
- himalaya CLI
- email envelope listing
- command line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
