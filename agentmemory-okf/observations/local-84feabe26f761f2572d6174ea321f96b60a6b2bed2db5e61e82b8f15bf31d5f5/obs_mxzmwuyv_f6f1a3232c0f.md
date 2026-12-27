---
type: CommandRun
title: Himalaya Gmail envelope search returns Dec 22 emails
description: Terminal executed himalaya CLI to list Gmail messages dated 2026-12-22
resource: agentmemory://observation/obs_mxzmwuyv_f6f1a3232c0f
tags: ["himalaya CLI", "email envelope search", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-23T04:30:28.039760+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search a Gmail account for envelopes dated December 22, 2026. The output returned a formatted table of message IDs, flags, subjects, senders, dates, and sizes, dominated by "Re: Hermes Agent" replies and several security notifications. This indicates routine email triage or monitoring activity via the command line.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 100 'date 2026-12-22' 2>&1 | tail -60
- Tool: terminal; status: ok; duration: 1128 ms
- Results include multiple "Re: Hermes Agent" threads from davec@mac.com
- Other senders: TurnKey GNU/Linux, Ground News, Quora Suggested Spaces, Plex
- Message IDs visible range from 114924 to 114936; dates span 2026-12-22 16:30-06:00 to 2026-12-23 03:45+00:00

## Concepts
- himalaya CLI
- email envelope search
- Gmail
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
