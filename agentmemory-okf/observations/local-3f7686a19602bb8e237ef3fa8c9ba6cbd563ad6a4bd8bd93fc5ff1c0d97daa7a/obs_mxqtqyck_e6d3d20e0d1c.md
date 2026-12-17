---
type: CommandRun
title: List Gmail Envelopes
description: Using himalaya CLI to fetch email message list
resource: agentmemory://observation/obs_mxqtqyck_e6d3d20e0d1c
tags: ["CLI email client", "himalaya", "Gmail API", "commandrun"]
timestamp: 2026-12-17T00:31:54.212666+00:00
source: agentmemory
session_id: local-3f7686a19602bb8e237ef3fa8c9ba6cbd563ad6a4bd8bd93fc5ff1c0d97daa7a
importance: 2
confidence: 1
---
# Summary

The user ran the himalaya CLI to list Gmail envelopes across multiple pages. This provides visibility into recent email communications, specifically a thread regarding "Hermes Agent".

## Facts
- Command executed: $H envelope list --account gmail --page 2 --page-size 15
- The email list contains multiple entries with subject "Re: Hermes Agent" from davec@mac.com
- Messages are identified by unique IDs (e.g., 114598, 114583)
- Included a notification about a Plex account sign-in

## Concepts
- CLI email client
- himalaya
- Gmail API

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
