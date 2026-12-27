---
type: CommandRun
title: Himalaya email search query failed with syntax error
description: Terminal command attempted to search emails after 2026-12-23
resource: agentmemory://observation/obs_my313cmo_ed11447b2e14
tags: ["Himalaya CLI email search query syntax", "command line argument parsing", "commandrun"]
timestamp: 2026-12-25T13:30:44.016359+00:00
source: agentmemory
session_id: local-11b9a04ba7a0eb5ad7beed320c28cd29280e97191143f9b8c6fa4e431fe6b37e
importance: 3
confidence: 1
---
# Summary

A terminal command using the Himalaya CLI to search emails after 2026-12-23 failed because the `-s 200` limit flag was not properly separated from the date filter. Himalaya's query parser expected a space, `and`, `or`, or end of input before the `-` character. The search did not return results.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-23" -s 200
- Himalaya error: cannot parse search emails query `after 2026-12-23 -s 200`
- Error detail: found '-' expected space between filters, `and`, `or`, or end of input
- Tool exit code: 0 (wrapper), himalaya itself returned an error message
- Task ID: cron:4146a8cc1cca:10718a53edbf460c93c2949f61a5962d

## Concepts
- Himalaya CLI email search query syntax
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
