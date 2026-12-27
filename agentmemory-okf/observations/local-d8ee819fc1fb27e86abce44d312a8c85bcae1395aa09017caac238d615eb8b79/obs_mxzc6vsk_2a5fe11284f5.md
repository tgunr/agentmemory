---
type: CommandRun
title: himalaya envelope list retrieves Gmail email headers
description: Terminal command listing 100 Gmail envelopes filtered by AWK
resource: agentmemory://observation/obs_mxzc6vsk_2a5fe11284f5
tags: ["email envelope listing", "himalaya CLI", "Gmail account access", "shell pipeline processing", "commandrun"]
timestamp: 2026-12-22T23:30:19.892151+00:00
source: agentmemory
session_id: local-d8ee819fc1fb27e86abce44d312a8c85bcae1395aa09017caac238d615eb8b79
importance: 4
confidence: 1
---
# Summary

A terminal command executed himalaya to list Gmail email envelopes with a page size of 100, formatting output with AWK to extract flags, sender, date, and size columns. The command completed successfully in 1.3 seconds, returning a list of recent emails from various newsletters and personal correspondence. This observation captures email metadata retrieval for potential downstream processing or analysis.

## Facts
- Tool: terminal, command ID call_22ab7e48bae46e92e9ce884e, duration 1313ms
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 100 piped through awk and head -110
- Status: ok, no error message
- Task ID: cron:4146a8cc1cca:aae558cded044b63a3b178c239e9106a
- Output contains email flags, sender, date, and size for recent Gmail messages
- Senders include Plex, Maker Forums, Ground News, Quora Digest, Trending on Nextdoor, MyMiniFactory, Shapr3D, and davec@mac.com

## Concepts
- email envelope listing
- himalaya CLI
- Gmail account access
- shell pipeline processing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
