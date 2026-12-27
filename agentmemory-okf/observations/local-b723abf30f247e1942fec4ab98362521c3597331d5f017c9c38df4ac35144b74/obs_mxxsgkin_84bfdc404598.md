---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing 25 recent Gmail message headers
resource: agentmemory://observation/obs_mxxsgkin_84bfdc404598
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T21:30:13.343637+00:00
source: agentmemory
session_id: local-b723abf30f247e1942fec4ab98362521c3597331d5f017c9c38df4ac35144b74
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list the 25 most recent Gmail envelope headers. The command succeeded and returned a formatted table including threads like "Re: Hermes Agent," Starlink and Google AI Studio notifications, Nextdoor alerts, and Quora Digest, with message IDs, flags, dates, and sizes visible.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | tail -40
- Command completed successfully in 750ms with no errors
- Output table shows email IDs 114852-114864 with flags, subjects, senders, dates, and sizes
- Multiple "Re: Hermes Agent" messages from davec@mac.com appear in the list
- Some messages are flagged with an asterisk (*) in the FLAGS column

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

_Importance: 3 · Confidence: 1_
