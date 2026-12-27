---
type: CommandRun
title: himalaya envelope list fails with invalid --folder argument
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_my36fky1_4dac54b20423
tags: ["himalaya CLI", "email client command line", "terminal command failure", "commandrun"]
timestamp: 2026-12-25T16:00:12.745219+00:00
source: agentmemory
session_id: local-014fec83f09e1b2e5a0e9e94f9244a321c12af56de0f575fec36b305aa9fe073
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes using the himalaya CLI with a --folder flag, but the envelope list subcommand does not accept that argument, causing the command to error. The usage message indicates only --account is supported for this subcommand. This shows a mismatch between the intended email folder filtering and himalaya's actual CLI interface.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 15 2&>1 | head -50
- Error: unexpected argument '--folder' found
- Correct usage per error output: himalaya envelope list --account <NAME>
- Tool exit code: 0, duration: 240ms, status: ok, is_error: false

## Concepts
- himalaya CLI
- email client command line
- terminal command failure

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
