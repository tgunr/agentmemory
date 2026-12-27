---
type: CommandRun
title: Himalaya CLI envelope list date filter failed
description: Terminal command attempting to list emails by date with himalaya
resource: agentmemory://observation/obs_mxzyp17l_8d75d04e239b
tags: ["himalaya CLI", "email envelope list", "command-line argument error", "commandrun"]
timestamp: 2026-12-23T10:00:18.273000+00:00
source: agentmemory
session_id: local-b41be683459808cc55cd0f695f3c11bd83ee35217d833439e0fbf98dd83c9592
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to query email envelopes via the himalaya CLI for dates 2026-12-22 and 2026-12-23. The date argument is not supported by himalaya envelope list, causing the second invocation to fail with an unexpected argument error, while the first returned a line count of 5.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-22 2&>1 | wc -l; echo "== today default =="; /opt/homebrew/bin/himalaya envelope list --account default date 2026-12-23 2&>1 | tail -30
- First invocation returned line count of 5
- Second invocation failed: error: unexpected argument 'date' found
- himalaya envelope list does not accept date as a positional argument
- Tool exit code 0, status ok, duration 213ms

## Concepts
- himalaya CLI
- email envelope list
- command-line argument error

_Importance: 4 · Confidence: 1_
