---
type: CommandRun
title: himalaya Gmail envelope list via terminal
description: Listed 25 recent Gmail emails using himalaya CLI
resource: agentmemory://observation/obs_mxyv1i1y_3909b14142be
tags: ["himalaya CLI", "email listing", "terminal command", "commandrun"]
timestamp: 2026-12-22T15:30:15.334712+00:00
source: agentmemory
session_id: local-02a051927d49a9c985b994726b3f911de48f77897fa3cb36ab6d7b8a3888e486
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list recent Gmail envelopes, returning a table of emails with subjects, senders, dates, and sizes. The command completed successfully in 947ms, showing mostly starred emails from services like Thingiverse, Plex, VoIP.ms, and personal threads from davec@mac.com dated 2026-12-22.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | head -60
- Status: ok, duration 947ms, no error
- Output includes email IDs 114893-114905 with flags, subjects, senders, dates, and sizes
- Senders include Thingiverse, Kilo, VoIP.ms, Plex, davec@mac.com, Makera, Quora Suggested Spaces, Quora Digest, Shapr3D
- Task ID: cron:4146a8cc1cca:623a3af651f44d9f8000e7b6441e2718

## Concepts
- himalaya CLI
- email listing
- terminal command

_Importance: 5 · Confidence: 1_
