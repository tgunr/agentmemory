---
type: CommandRun
title: Email sender frequency analysis via himalaya
description: Ran /tmp/triage_parse.py to count emails by sender after 2026-12-18
resource: agentmemory://observation/obs_mxxkz5fc_d13b82b18ad1
tags: ["email triage", "himalaya CLI", "sender frequency analysis", "envelope search", "commandrun"]
timestamp: 2026-12-21T18:00:43.320537+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 4
confidence: 1
---
# Summary

A Python script was executed to analyze recent email volume by sender across two himalaya accounts. It used the himalaya CLI to search envelopes after 2026-12-18 and printed sender frequency counts, revealing davec@carltontc.com dominates the default account and davec@mac.com dominates gmail.

## Facts
- Script /tmp/triage_parse.py queried /opt/homebrew/bin/himalaya envelope search for accounts 'default' and 'gmail', page size 500, after 2026-12-18
- 'default' account returned 167 emails; top sender davec@carltontc.com with 41 emails
- 'gmail' account returned 110 emails; top sender davec@mac.com with 66 emails
- Command completed successfully with exit code 0 in 3167ms

## Concepts
- email triage
- himalaya CLI
- sender frequency analysis
- envelope search

## Files
- `/tmp/triage_parse.py`

_Importance: 4 · Confidence: 1_
