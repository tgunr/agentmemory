---
type: CommandRun
title: himalaya envelope list help displayed via terminal
description: Ran himalaya CLI help for envelope list subcommand
resource: agentmemory://observation/obs_my2aa8c6_cb2616d57b67
tags: ["himalaya CLI", "email envelope list", "command-line help", "commandrun"]
timestamp: 2026-12-25T01:00:15.414146+00:00
source: agentmemory
session_id: local-dd7fb751b04129ed8456a7bd33ffff5db1b80b22fb9a96abfd8c14d6aa924f1e
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to display the help for the himalaya email CLI's envelope list subcommand. The output details options for listing email envelopes including mailbox selection, pagination, width control, and rendering preferences. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok, duration: 241ms
- Lists envelopes for the active account, ordered by date descending
- Key options: --mailbox, --page (default 1), --page-size (default 25), --max-width, --recipient, --has-attachment, --config
- Task ID: cron:4146a8cc1cca:7c293c8a65fe4c389aaca2fcf63c5339

## Concepts
- himalaya CLI
- email envelope list
- command-line help

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
