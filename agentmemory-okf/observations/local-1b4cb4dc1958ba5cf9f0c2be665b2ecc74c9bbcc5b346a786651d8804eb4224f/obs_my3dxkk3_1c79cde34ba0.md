---
type: CommandRun
title: Himalaya CLI envelope list rejects --folder argument
description: Terminal command attempted to list Gmail INBOX envelopes using invalid flag
resource: agentmemory://observation/obs_my3dxkk3_1c79cde34ba0
tags: ["himalaya CLI", "email envelope listing", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-25T19:30:09.363925+00:00
source: agentmemory
session_id: local-1b4cb4dc1958ba5cf9f0c2be665b2ecc74c9bbcc5b346a786651d8804eb4224f
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to use himalaya to list email envelopes from the Gmail INBOX folder, but the --folder argument is not supported by the himalaya envelope list subcommand. The command failed with an argument error, indicating the CLI syntax needs correction to list envelopes without specifying a folder.

## Facts
- Command: cd /tmp >&& /opt/homebrew/bin/himalaya envelope list --account gmail --folder INBOX --page-size 25 2>&1 | head -60
- Error output: unexpected argument '--folder' found
- Expected usage: himalaya envelope list --account <NAME>
- Exit code: 0, duration: 209ms
- Task ID: cron:4146a8cc1cca:ca2cc835d3634130a499582fa1e39739

## Concepts
- himalaya CLI
- email envelope listing
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
