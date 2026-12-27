---
type: CommandRun
title: himalaya email envelope listing via terminal
description: Listed email headers for default and gmail accounts
resource: agentmemory://observation/obs_my0dpnvw_c92c23901662
tags: ["himalaya CLI", "email envelope listing", "shell pipeline", "email metadata extraction", "commandrun"]
timestamp: 2026-12-23T17:00:41.900466+00:00
source: agentmemory
session_id: local-d76a6bf6bee3e754eb919aa9d0a55b9d207eae65b6dc2f038cda3230900eaace
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelope metadata (size, sender, date) across paginated results for two mail accounts. The command parsed pipe-delimited output with awk, deduplicated by sender, and returned successfully after ~13.5 seconds, revealing recent email traffic from services like Amazon, Robinhood, and personal addresses.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list for accounts "default" and "gmail"
- Iterated 8 pages of 25 messages per account using a bash for loop
- Extracted size, sender, and date columns using awk with ┆ delimiter and trimming whitespace
- Output sorted unique by sender, limited to 120 entries per account via head
- Command completed successfully in 13539 ms with no error
- Sample senders include Amazon.com, Robinhood, davec@carltontc.com, Medium Daily Digest, Optery
- Timestamps span 2026-12-20 to 2026-12-22 with timezone offsets such as -06:00, +00:00, -08:00

## Concepts
- himalaya CLI
- email envelope listing
- shell pipeline
- email metadata extraction

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
