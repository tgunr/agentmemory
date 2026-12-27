---
type: CommandRun
title: himalaya envelope list rejected 'date' argument
description: Cron task querying email envelopes for default/gmail accounts on 2026-12-24 and 2026-12-25
resource: agentmemory://observation/obs_my38kseb_dbab518b6598
tags: ["CLI command syntax", "himalaya email client", "shell loop", "commandrun"]
timestamp: 2026-12-25T17:00:14.915650+00:00
source: agentmemory
session_id: local-31413c47c5de16941cd2e7f23da773b03cbfd1cefbe3ef0ddb9eaf045d71b79b
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to list himalaya email envelopes using a positional date argument, but the CLI rejected it with exit code 2. All four account/date combinations failed identically, so no email data was retrieved. The command syntax needs to be corrected to use supported himalaya options instead of a bare date operand.

## Facts
- Command: for a in default gmail; do for d in 2026-12-24 2026-12-25; do echo === $a $d ===; /opt/homebrew/bin/himalaya envelope list --account $a --page-size 60 date $d 2>&1; done; done
- Tool: terminal, duration 435 ms, exit code 2, status error
- Error message: unexpected argument 'date' found; himalaya envelope list does not accept a positional date argument
- Affected accounts: default, gmail; dates: 2026-12-24, 2026-12-25

## Concepts
- CLI command syntax
- himalaya email client
- shell loop

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
