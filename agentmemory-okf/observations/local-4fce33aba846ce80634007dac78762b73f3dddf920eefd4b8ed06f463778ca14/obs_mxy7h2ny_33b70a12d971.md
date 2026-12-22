---
type: CommandRun
title: himalaya unread email search rejected with invalid query syntax
description: Terminal search for unread emails across default and gmail accounts
resource: agentmemory://observation/obs_mxy7h2ny_33b70a12d971
tags: ["himalaya email CLI", "email search query syntax", "command-line tool error handling", "commandrun"]
timestamp: 2026-12-22T04:30:31.102362+00:00
source: agentmemory
session_id: local-4fce33aba846ce80634007dac78762b73f3dddf920eefd4b8ed06f463778ca14
importance: 3
confidence: 1
---
# Summary

The agent ran himalaya CLI to find unread emails for two accounts, but `unread` is not a valid search term in himalaya's query grammar. The valid filters are `flag`, `from`, `to`, `subject`, `body`, `date`, `after`, `not`, or nested filters, so the email retrieval workflow must be rewritten using supported syntax.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -- unread and same for account gmail
- Error: cannot parse search emails query `unread`; expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Both account queries (default and gmail) failed with identical parse error
- Exit code was 0 despite errors; duration 1117ms; task_id cron:4146a8cc1cca:6b4a1318a4784243bb4a442d382232e8

## Concepts
- himalaya email CLI
- email search query syntax
- command-line tool error handling

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
