---
type: Error
title: Himalaya email search failed: flag misparsed into query
description: Cron task searching Gmail envelopes after 2026-12-22
resource: agentmemory://observation/obs_my119uou_cf3a55edaab2
tags: ["himalaya CLI", "email search query syntax", "Gmail envelope search", "error"]
timestamp: 2026-12-24T04:00:15.006261+00:00
source: agentmemory
session_id: local-0d1ee1e3c4a663356ac9e5c45a6026bc4bf69933311c51adb2e8d55c2cbbcfb0
importance: 3
confidence: 1
---
# Summary

The himalaya envelope search misinterpreted --page-size as part of the query string, causing a parse error. The --page-size flag needs to be placed before the query or the query quoting adjusted so the filter ends cleanly after the date.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-22" --page-size 60
- Error: cannot parse search emails query `after 2026-12-22 --page-size 60`
- Parser expected space between filters, `and`, `or`, or end of input after date; found '-' from --page-size
- Exit code 0 reported but is_error false; no emails returned

## Concepts
- himalaya CLI
- email search query syntax
- Gmail envelope search

_Importance: 3 · Confidence: 1_
