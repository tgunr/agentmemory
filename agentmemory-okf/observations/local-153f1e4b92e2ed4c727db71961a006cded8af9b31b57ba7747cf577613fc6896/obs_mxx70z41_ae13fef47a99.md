---
type: CommandRun
title: himalaya envelope list fails with unexpected date argument
description: Terminal command for default and gmail accounts exited with code 2
resource: agentmemory://observation/obs_mxx70z41_ae13fef47a99
tags: ["CLI argument validation", "himalaya email client", "command syntax error", "commandrun"]
timestamp: 2026-12-21T11:30:13.825574+00:00
source: agentmemory
session_id: local-153f1e4b92e2ed4c727db71961a006cded8af9b31b57ba7747cf577613fc6896
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email envelopes from two himalaya accounts (default and gmail) using a positional `date 2026-12-20` argument, but the `himalaya envelope list` subcommand rejects that argument, causing both invocations to fail with exit code 2. The command syntax must be corrected to use the proper option flag for date filtering if himalaya supports it.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 40 date 2026-12-20
- Same command repeated for account gmail
- Error: unexpected argument 'date' found; himalaya envelope list does not accept a positional date argument
- Exit code: 2, duration: 198ms, is_error: true
- Both account invocations produced identical usage errors

## Concepts
- CLI argument validation
- himalaya email client
- command syntax error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
