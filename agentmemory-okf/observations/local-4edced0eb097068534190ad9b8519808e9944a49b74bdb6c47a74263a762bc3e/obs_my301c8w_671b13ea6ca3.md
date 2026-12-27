---
type: CommandRun
title: Email sender frequency analysis via himalaya
description: Terminal command listing envelope senders for two email accounts
resource: agentmemory://observation/obs_my301c8w_671b13ea6ca3
tags: ["Himalaya email CLI", "shell pipeline data processing", "email sender frequency analysis", "commandrun"]
timestamp: 2026-12-25T13:01:10.592338+00:00
source: agentmemory
session_id: local-4edced0eb097068534190ad9b8519808e9944a49b74bdb6c47a74263a762bc3e
importance: 4
confidence: 1
---
# Summary

A shell command used the himalaya CLI to enumerate email envelopes across two accounts (default and gmail), extracting sender addresses from paginated output and ranking them by frequency. The result shows davec@carltontc.com dominates the default account with 13 messages, while davec@mac.com leads gmail with 44 messages. This provides a quick audit of which senders contribute most to each inbox.

## Facts
- Command ran for 3831ms with exit code 0 and no error
- Tool used: /opt/homebrew/bin/himalaya envelope list
- Two accounts analyzed: default and gmail
- Each account iterated pages 1-3 with page-size 25
- Field $4 (sender) extracted using awk with ┆ delimiter
- Default account top sender: davec@carltontc.com (13 messages)
- Gmail account top sender: davec@mac.com (44 messages)

## Concepts
- Himalaya email CLI
- shell pipeline data processing
- email sender frequency analysis

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
