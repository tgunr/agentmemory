---
type: CommandRun
title: Himalaya envelope list rejected --folder flag
description: Terminal command failed due to unsupported argument
resource: agentmemory://observation/obs_mxxdgfgl_c1e91559a729
tags: ["Himalaya CLI", "email envelope listing", "command line argument validation", "commandrun"]
timestamp: 2026-12-21T14:30:12.549177+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from Gmail INBOX using Himalaya CLI, but failed because the `envelope list` subcommand does not support the `--folder` argument. The command only accepts `--account <NAME>`, so INBOX filtering was not applied and the operation returned a usage error.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2&>1 | head -50
- Error: unexpected argument '--folder' found
- Usage: himalaya envelope list --account <NAME> only accepts --account
- Exit code was 0 despite error message in output
- Duration: 231ms

## Concepts
- Himalaya CLI
- email envelope listing
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
