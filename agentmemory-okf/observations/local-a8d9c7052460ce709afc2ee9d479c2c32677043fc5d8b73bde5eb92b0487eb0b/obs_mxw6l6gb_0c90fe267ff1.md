---
type: CommandRun
title: himalaya envelope list rejected invalid date argument
description: Terminal command to list Gmail envelopes for 2026-12-20 failed with usage error
resource: agentmemory://observation/obs_mxw6l6gb_0c90fe267ff1
tags: ["himalaya CLI", "email envelope listing", "command line argument error", "commandrun"]
timestamp: 2026-12-20T18:30:10.667998+00:00
source: agentmemory
session_id: local-a8d9c7052460ce709afc2ee9d479c2c32677043fc5d8b73bde5eb92b0487eb0b
importance: 3
confidence: 1
---
# Summary

A terminal invocation of himalaya envelope list for the Gmail account included a positional date argument (2026-12-20), which the CLI does not accept. The command printed a usage error instead of envelope data, though the shell exit code was 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail date 2026-12-20 2&>1 | head -40
- Error output: error: unexpected argument 'date' found
- Exit code: 0, duration: 223 ms, status: ok, is_error: false
- Tool: terminal, task_id: cron:4146a8cc1cca:76c2bf0b579343d3aea9f31261edc95c

## Concepts
- himalaya CLI
- email envelope listing
- command line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
