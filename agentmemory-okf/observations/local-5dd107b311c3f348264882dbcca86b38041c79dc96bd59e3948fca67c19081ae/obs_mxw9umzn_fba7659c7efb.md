---
type: CommandRun
title: himalaya envelope search for emails dated 2026-12-20
description: Terminal command run via cron task
resource: agentmemory://observation/obs_mxw9umzn_fba7659c7efb
tags: ["himalaya email CLI", "envelope search", "terminal command", "commandrun"]
timestamp: 2026-12-20T20:01:30.851293+00:00
source: agentmemory
session_id: local-5dd107b311c3f348264882dbcca86b38041c79dc96bd59e3948fca67c19081ae
importance: 4
confidence: 1
---
# Summary

A himalaya CLI envelope search was executed against the default mail account for messages dated 2026-12-20. The command completed successfully in 1597 ms and returned a table of email headers including IDs, subjects, senders, dates, and sizes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default -s 100 --max-width 200 "date 2026-12-20" 2>&1
- Status: ok, duration 1597 ms, no error
- Task ID: cron:4146a8cc1cca:7bdf5da2457046ed83ab22079dbd7a4a
- Tool call ID: call_da20616bfb1a2caa3dba14d8
- Search returned emails received on 2026-12-20 from senders including ACME DOLL, Product Hunt Daily, U.S. Department of Veterans Affairs, AAA Northeast, and others

## Concepts
- himalaya email CLI
- envelope search
- terminal command

_Importance: 4 · Confidence: 1_
