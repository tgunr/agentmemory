---
type: CommandRun
title: Search gmail envelopes via himalaya
description: Running terminal command to search for urgent emails
resource: agentmemory://observation/obs_mxoxa6d4_37af3fc4eb1e
tags: ["CLI search", "himalaya envelope", "gmail integration", "commandrun"]
timestamp: 2026-12-15T16:35:17.560183+00:00
source: agentmemory
session_id: local-30b19ab6df1ea51336018a63a6a58c45503bb259b4256b4768da2c1c0e6e6ce2
importance: 3
confidence: 1
---
# Summary

The user attempted to search for Gmail envelopes with the subject "urgent" using the himalaya CLI. The search completed successfully but yielded no matching results.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 100 --json "subject urgent"
- The search returned zero envelopes: {"envelopes":[]}
- Exit code was 0 (success)

## Concepts
- CLI search
- himalaya envelope
- gmail integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
