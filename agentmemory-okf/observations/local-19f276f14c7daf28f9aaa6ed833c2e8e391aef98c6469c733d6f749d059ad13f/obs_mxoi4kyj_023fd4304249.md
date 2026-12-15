---
type: CommandRun
title: List Gmail envelopes using Himalaya
description: Executing terminal command to fetch email metadata
resource: agentmemory://observation/obs_mxoi4kyj_023fd4304249
tags: ["CLI email client", "himalaya", "Gmail API", "JSON output", "commandrun"]
timestamp: 2026-12-15T09:31:02.299439+00:00
source: agentmemory
session_id: local-19f276f14c7daf28f9aaa6ed833c2e8e391aef98c6469c733d6f749d059ad13f
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya CLI to list the 25 most recent email envelopes from a Gmail account in JSON format. This provides a summary of recent incoming communications and their metadata.

## Facts
- Command used: himalaya envelope list --account gmail --page-size 25 --json
- Output includes message IDs, subjects, senders, and timestamps
- Recent emails include subjects regarding "HARVEY HOLIDAY DEALS!", "The Daily Ground", and "Nextdoor Local News"
- The command redirects errors to /tmp/herr2.txt for debugging

## Concepts
- CLI email client
- himalaya
- Gmail API
- JSON output

## Files
- `/tmp/herr2.txt`

_Importance: 3 · Confidence: 1_
