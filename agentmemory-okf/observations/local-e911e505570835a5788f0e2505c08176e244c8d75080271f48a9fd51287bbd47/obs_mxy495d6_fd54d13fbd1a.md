---
type: CommandRun
title: Himalaya email search query failed due to syntax error
description: Terminal command run to search Gmail emails by date
resource: agentmemory://observation/obs_mxy495d6_fd54d13fbd1a
tags: ["Himalaya email client", "CLI email search query syntax", "command-line flag parsing", "commandrun"]
timestamp: 2026-12-22T03:00:22.506775+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 4
confidence: 1
---
# Summary

A terminal command was run to search Gmail emails dated 2026-12-21 using the himalaya email client. The query failed because the Himalaya query parser could not handle `--page-size` appended directly after the date filter without a separating `and`/`or` operator or end of input. The command returned exit code 0 but produced an error message on stderr indicating invalid query syntax.

## Facts
- Command executed: cd ~; /opt/homebrew/bin/himalaya envelope search --account gmail date 2026-12-21 --page-size 60 2>&1 | head -70
- Error: cannot parse search emails query `date 2026-12-21 --page-size 60`; parser found `-` and expected space between filters, `and`, `or`, or end of input
- Duration: 1528 ms; exit code: 0; is_error: false
- Task ID: cron:4146a8cc1cca:2fb26c63567c408ea2a3bbf870f923a3

## Concepts
- Himalaya email client
- CLI email search query syntax
- command-line flag parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
