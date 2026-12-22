---
type: CommandRun
title: himalaya envelope list help output retrieved
description: Ran `/opt/homebrew/bin/himalaya envelope list --help` via terminal
resource: agentmemory://observation/obs_mxwbyy5e_14cc62b7c3ce
tags: ["CLI email client", "himalaya envelope list", "command-line help output", "commandrun"]
timestamp: 2026-12-20T21:00:51.170271+00:00
source: agentmemory
session_id: local-b2467e248e78f94954ba383770de442808d63a26a7f1b6a91375354b7533feee
importance: 3
confidence: 1
---
# Summary

A terminal command was run to display the help for `himalaya envelope list`, a CLI email tool. The output documents options for mailbox selection, pagination, table width, recipient/sender rendering, and attachment population. The command succeeded with exit code 0.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok, no error
- Envelopes are ordered by date descending (most recent first)
- Default page size is 25 when neither `envelope.list.page-size` config nor `--page-size` flag is set
- `--has-attachment` flag is opt-in because it may cost an extra lookup per envelope depending on backend
- `--recipient` renders recipients (To:) instead of senders (From:), useful for sent folders

## Concepts
- CLI email client
- himalaya envelope list
- command-line help output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
