---
type: CommandRun
title: himalaya envelope list --help output captured
description: Terminal command executed to view himalaya CLI envelope list options
resource: agentmemory://observation/obs_my2pb0r6_2a4ee0a1fd45
tags: ["CLI help output", "email envelope listing", "himalaya mail client", "commandrun"]
timestamp: 2026-12-25T08:00:46.482410+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 2
confidence: 1
---
# Summary

A terminal command was run to display the help output for `himalaya envelope list`, showing available options for listing email envelopes including mailbox selection, pagination, width control, recipient rendering, attachment flags, and config override. The command completed successfully with exit code 0 in 551ms.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok, no error
- Duration: 551ms
- Tool name: terminal, task_id: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5
- Help text describes options: --mailbox, --page, --page-size, --max-width, --recipient, --has-attachment, --config

## Concepts
- CLI help output
- email envelope listing
- himalaya mail client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
