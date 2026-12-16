---
type: CommandRun
title: Search email envelopes for deadlines
description: Using himalaya CLI to search Gmail account
resource: agentmemory://observation/obs_mxp2jijh_c9f39aeec32e
tags: ["email search", "himalaya CLI", "envelope search", "commandrun"]
timestamp: 2026-12-15T19:02:31.325449+00:00
source: agentmemory
session_id: local-e0252139d301a32fe77e1c5bf4c1ff1f736101c102680ea1f1c7ba00924cbaf6
importance: 3
confidence: 1
---
# Summary

The agent searched the Gmail account via the himalaya CLI for any messages containing the word "deadline" in the subject or body since 2026-12-14. Multiple recent email envelopes were identified, though they all share the subject "Re: Hermes Agent".

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail --json --page-size 50 "after 2026-12-14 and (body deadline or subject deadline)"
- Found 4 envelopes related to "Re: Hermes Agent" from davec@mac.com to davec@polymicro.net
- Envelope IDs: 114526, 114525, 114520, 114514
- Dates found range from 2026-12-15T09:06:03-06:00 to 2026-12-15T11:33:24-06:00

## Concepts
- email search
- himalaya CLI
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
