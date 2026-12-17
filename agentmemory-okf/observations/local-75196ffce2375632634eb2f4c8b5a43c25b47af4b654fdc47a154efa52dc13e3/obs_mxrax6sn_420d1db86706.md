---
type: CommandRun
title: Search for urgent emails in Gmail and iCloud
description: Running himalaya CLI to filter high-priority envelopes
resource: agentmemory://observation/obs_mxrax6sn_420d1db86706
tags: ["CLI email client", "himalaya", "email filtering", "commandrun"]
timestamp: 2026-12-17T08:32:38.567893+00:00
source: agentmemory
session_id: local-75196ffce2375632634eb2f4c8b5a43c25b47af4b654fdc47a154efa52dc13e3
importance: 3
confidence: 1
---
# Summary

The user executed a shell command to scan multiple email accounts for urgent messages using the himalaya CLI. The search successfully identified two urgent emails from Nextdoor across Gmail and iCloud accounts.

## Facts
- Command used himalaya envelope list for both 'gmail' and 'default' (icloud) accounts
- Filtered results using grep for keywords: family, manager, boss, urgent, deadline, due
- Found one urgent email in Gmail (ID: 114610) from Trending on Nextdoor dated 2026-12-16
- Found one urgent email in iCloud (ID: 369446) from Trending on Nextdoor dated 2026-12-16

## Concepts
- CLI email client
- himalaya
- email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
