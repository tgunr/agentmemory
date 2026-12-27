---
type: CommandRun
title: macOS log search for Media.localized messages
description: Ran log show predicate query on user device for 2026-12-24
resource: agentmemory://observation/obs_my22f5qs_1b89e7320ba0
tags: ["macOS log show", "Media.localized", "system log search", "macOS ログ検索", "commandrun"]
timestamp: 2026-12-24T21:20:08.404383+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 3
confidence: 1
---
# Summary

A terminal command searched macOS system logs for "Media.localized" event messages on 2026-12-24 between 00:00 and 15:20. The command completed successfully after roughly 103 seconds with exit code 0, but the returned output contains only the log invocation record, indicating no matching localized media events were found within the time window.

## Facts
- Tool: terminal, command: log show --start "2026-12-24 00:00:00" --end "2026-12-24 15:20:00" --predicate 'eventMessage CONTAINS[c] "Media.localized"' 2>/dev/null | grep -v "^Timestamp" | cut -c1-300 | head -60
- Device: user
- Duration: 102857 ms (~103 seconds)
- Exit code: 0, status: ok, no error message
- Task ID: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
- Captured output only shows the log command invocation itself; no matching Media.localized event messages appear in the result

## Concepts
- macOS log show
- Media.localized
- system log search
- macOS ログ検索

_Importance: 3 · Confidence: 1_
