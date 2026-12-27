---
type: CommandRun
title: Himalaya email search query fails due to unsupported syntax
description: Terminal command using himalaya CLI to search Gmail unread emails from 2026-12-23
resource: agentmemory://observation/obs_my246fvm_352327ded2b0
tags: ["himalaya CLI", "email search query syntax", "IMAP mail search", "commandrun"]
timestamp: 2026-12-24T22:09:20.866626+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 5
confidence: 1
---
# Summary

A himalaya CLI envelope search command was executed to find unread Gmail emails from December 23, 2026. The query syntax `unread and date 2026-12-23` was rejected because `unread` is not a valid filter keyword at that position; himalaya expects `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, `not`, or nested filters instead. The pipeline exit code was 0 despite the error because head consumed the output successfully.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -m "[Gmail]/All Mail" --page-size 100 'unread and date 2026-12-23' 2&>1 | head -40
- Error: cannot parse search emails query `unread and date 2026-12-23`
- Himalaya parser expected: not, date, after, from, to, subject, body, flag, or (nested filter)
- Exit code was 0 because the error text went to stdout and head succeeded in the pipeline
- Command duration: 1575ms
- Task ID: cron:4146a8cc1cca:5301d6380dd846fcb4ec4531041ac969

## Concepts
- himalaya CLI
- email search query syntax
- IMAP mail search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
