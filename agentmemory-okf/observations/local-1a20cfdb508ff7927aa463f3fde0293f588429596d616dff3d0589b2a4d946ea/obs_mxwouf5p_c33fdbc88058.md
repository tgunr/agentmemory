---
type: CommandRun
title: himalaya envelope list --help output captured
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxwouf5p_c33fdbc88058
tags: ["himalaya", "email client CLI", "envelope list", "command-line options", "commandrun"]
timestamp: 2026-12-21T03:01:14.941674+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 2
confidence: 1
---
# Summary

A terminal command was run to display the help text for himalaya's `envelope list` subcommand. The output confirms himalaya is a terminal email client where envelopes are sorted newest-first, with pagination (default page size 25) and optional attachment lookup. This documents the CLI's email enumeration capabilities and available flags.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --help 2&>1 | head -40
- Tool: terminal, exit_code: 0, duration_ms: 198, status: ok
- himalaya envelope list lists envelopes for the active account, ordered by date descending (most recent first)
- Options: -m/--mailbox, -p/--page (default 1), -s/--page-size (default 25), -w/--max-width, -r/--recipient, --has-attachment, -c/--config
- Use `envelope search` to filter/sort with shared search query DSL; --has-attachment is opt-in due to extra backend lookup cost
- Task ID: cron:4146a8cc1cca:00e58c0b058445b7ac32e853530e476e

## Concepts
- himalaya
- email client CLI
- envelope list
- command-line options

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
