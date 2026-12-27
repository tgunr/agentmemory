---
type: CommandRun
title: Himalaya email search returns empty results
description: Terminal command searched unseen emails after 2026-12-23
resource: agentmemory://observation/obs_my2unmhf_90e3038898dd
tags: ["Himalaya email CLI", "envelope search", "terminal command", "commandrun"]
timestamp: 2026-12-25T10:30:32.595544+00:00
source: agentmemory
session_id: local-965b1cacec3cd861135667010d4c25117802148291f563967792cd08273c4c32
importance: 3
confidence: 1
---
# Summary

A terminal command ran Himalaya's envelope search for the default account, filtering unflagged unseen emails after 2026-12-23 with a limit of 50. The command completed successfully with exit code 0 but returned an empty result set, indicating no emails matched the search criteria.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope search --account default -s 50 not flag seen and after 2026-12-23 2>&1 | head -30
- Tool: terminal, status: ok, exit code: 0, duration: 1275ms
- Output: empty email table with headers ID, FLAGS, SUBJECT, FROM, DATE, SIZE; no matching emails found
- Task ID: cron:4146a8cc1cca:bb0341360743437da292ad174c79a94f

## Concepts
- Himalaya email CLI
- envelope search
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
