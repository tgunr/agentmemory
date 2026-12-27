---
type: CommandRun
title: himalaya envelope list executed via terminal
description: Listed email envelopes from default account using himalaya CLI
resource: agentmemory://observation/obs_mxznzbkx_60ddfc6d4807
tags: ["himalaya email client", "envelope list", "terminal command", "commandrun"]
timestamp: 2026-12-23T05:00:22.497893+00:00
source: agentmemory
session_id: local-15cdfcf9ec4e5703f91bbb23b672f3978d6598bf1f9f9209870790d88e79805b
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list email envelopes using the himalaya CLI email client. The command targeted the default account with a page size of 60, and the output was processed with awk to display sender, timestamp, and size columns. The operation succeeded, returning a list of recent emails from various senders.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60
- Output piped through awk -F'┆' 'NR>4{print $4, $5, $6}' | head -60 to extract sender, date, and size fields
- Command completed successfully in 1333ms with no error
- Task ID: cron:4146a8cc1cca:8ac0aadc09094807890012ae2aeec539
- Output contains 60 email envelopes with senders including Bill O'Reilly, davec@carltontc.com, Smithery Security Team, Klarna, Amazon.com, and others
- Email timestamps range from 2026-12-22 to 2026-12-23, sizes range from ~9 KiB to ~144 KiB

## Concepts
- himalaya email client
- envelope list
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
