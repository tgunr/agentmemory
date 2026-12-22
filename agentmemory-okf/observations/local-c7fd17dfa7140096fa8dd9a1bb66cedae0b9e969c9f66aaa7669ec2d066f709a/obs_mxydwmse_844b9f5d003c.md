---
type: CommandRun
title: himalaya envelope list --help displayed
description: Terminal help output for email envelope listing command
resource: agentmemory://observation/obs_mxydwmse_844b9f5d003c
tags: ["himalaya CLI email client", "envelope list command", "command-line help output", "commandrun"]
timestamp: 2026-12-22T07:30:34.718188+00:00
source: agentmemory
session_id: local-c7fd17dfa7140096fa8dd9a1bb66cedae0b9e969c9f66aaa7669ec2d066f709a
importance: 3
confidence: 1
---
# Summary

The user requested help for the `himalaya envelope list` command via terminal. The command succeeded and displayed usage information showing how to list email envelopes with pagination, mailbox selection, and rendering options. This matters for understanding the himalaya CLI email client interface.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Exit code: 0, status: ok, no error
- Lists envelopes for active account regardless of backend, ordered by date descending
- Usage: himalaya envelope list [OPTIONS]
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Envelope search can filter/sort with shared search query DSL

## Concepts
- himalaya CLI email client
- envelope list command
- command-line help output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
