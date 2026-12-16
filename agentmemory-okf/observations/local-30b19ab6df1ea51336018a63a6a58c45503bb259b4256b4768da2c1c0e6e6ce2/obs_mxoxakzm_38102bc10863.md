---
type: CommandRun
title: Search for unread envelopes via Himalaya CLI
description: Running terminal command to query email envelopes
resource: agentmemory://observation/obs_mxoxakzm_38102bc10863
tags: ["CLI", "himalaya", "email envelopes", "JSON output", "commandrun"]
timestamp: 2026-12-15T16:35:36.514573+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 2
confidence: 1
---
# Summary

The user attempted to find unread envelopes using the Himalaya CLI with the 'flag unread' query. No matching envelopes were found in the default account.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 100 --json "flag unread"
- The search returned an empty list of envelopes: []
- Exit code was 0 (success)

## Concepts
- CLI
- himalaya
- email envelopes
- JSON output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
