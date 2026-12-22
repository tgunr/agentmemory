---
type: CommandRun
title: Himalaya email search returned empty results
description: Searched Gmail account for emails dated 2026-12-21 on page 2
resource: agentmemory://observation/obs_mxy4a7na_7255849a0bb8
tags: ["himalaya CLI email search", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T03:01:12.118659+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search the Gmail account for envelopes on 2026-12-21, page 2. The query completed successfully but returned an empty result set, indicating no emails matched the criteria on that page/date.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 60 --page 2 date 2026-12-21
- Result: empty table with headers ID, FLAGS, SUBJECT, FROM, DATE, SIZE; no email rows returned
- Exit code: 0, duration: 777ms, status: ok, no error message
- Task ID: cron:4146a8cc1cca:2fb26c63567c408ea2a3bbf870f923a3

## Concepts
- himalaya CLI email search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
