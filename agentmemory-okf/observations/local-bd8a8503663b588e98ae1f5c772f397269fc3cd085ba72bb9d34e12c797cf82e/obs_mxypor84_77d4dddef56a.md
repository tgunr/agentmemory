---
type: CommandRun
title: himalaya email search fails with invalid query syntax
description: Terminal command searched unseen emails across default and gmail accounts
resource: agentmemory://observation/obs_mxypor84_77d4dddef56a
tags: ["himalaya CLI email search query syntax", "flag filter for unseen emails", "commandrun"]
timestamp: 2026-12-22T13:00:22.612870+00:00
source: agentmemory
session_id: local-bd8a8503663b588e98ae1f5c772f397269fc3cd085ba72bb9d34e12c797cf82e
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list unseen emails using himalaya's envelope search on two accounts, but the query syntax was rejected. Himalaya does not accept a bare "unseen" term; it requires structured filters such as flag, from, to, subject, body, date, or after. The command failed for both accounts with the same parsing error, though the surrounding tool reported success.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --query "unseen" --page-size 30 and same for account gmail
- Error: cannot parse search emails query `--query unseen --page-size 30`; expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Both accounts (default and gmail) produced identical parse errors
- Tool wrapper reported is_error: false and exit_code: 0 despite stderr error output
- Duration: 1394 ms; task ID: cron:4146a8cc1cca:e9115b0a500440299299524bc124b566

## Concepts
- himalaya CLI email search query syntax
- flag filter for unseen emails

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
