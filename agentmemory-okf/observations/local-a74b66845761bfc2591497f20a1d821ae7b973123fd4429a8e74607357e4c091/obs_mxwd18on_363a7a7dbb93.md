---
type: CommandRun
title: himalaya envelope search failed on "unseen" query
description: Searched unseen emails across default and gmail accounts
resource: agentmemory://observation/obs_mxwd18on_363a7a7dbb93
tags: ["himalaya email CLI search syntax", "unseen email filtering", "commandrun"]
timestamp: 2026-12-20T21:30:37.751744+00:00
source: agentmemory
session_id: local-a74b66845761bfc2591497f20a1d821ae7b973123fd4429a8e74607357e4c091
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to list unseen emails using himalaya's envelope search on two accounts (default and gmail). The query `unseen --page-size 30` was rejected because himalaya's search parser does not recognize `unseen` as a valid keyword; it requires field-based filters like `from`, `subject`, `flag`, etc. The command completed without a tool-level error, but the email search itself failed for both accounts.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search --account default "unseen" --page-size 30 and same for --account gmail
- Error: cannot parse search emails query `unseen --page-size 30`; himalaya expects `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Both default and gmail accounts returned identical parse errors
- Command exit_code: 0, duration_ms: 1156, status: ok, is_error: false

## Concepts
- himalaya email CLI search syntax
- unseen email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
