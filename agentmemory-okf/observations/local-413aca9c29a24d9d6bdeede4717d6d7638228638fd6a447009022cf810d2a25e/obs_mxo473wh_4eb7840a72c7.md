---
type: CommandRun
title: List Gmail envelopes using Himalaya
description: Executed terminal command to fetch recent email metadata
resource: agentmemory://observation/obs_mxo473wh_4eb7840a72c7
tags: ["CLI email client", "himalaya", "Gmail API", "JSON parsing", "commandrun"]
timestamp: 2026-12-15T03:01:05.537926+00:00
source: agentmemory
session_id: local-413aca9c29a24d9d6bdeede4717d6d7638228638fd6a447009022cf810d2a25e
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command to list recent Gmail messages using the Himalaya CLI tool. The command output a JSON list of email envelopes to inspect recent communications and their metadata.

## Facts
- Used 'himalaya envelope list' with --account gmail and --json flags
- Retrieved the last 20 envelopes
- Output contains email IDs, message-ids, subjects, senders, and dates
- Example subjects include: "The Daily Ground Dec 14th", "1 dead in crash in The Woodlands", "Re: Hermes Agent"

## Concepts
- CLI email client
- himalaya
- Gmail API
- JSON parsing

## Files
- `/tmp/list_gmail.json`
- `/tmp/e2.txt`

_Importance: 3 · Confidence: 1_
