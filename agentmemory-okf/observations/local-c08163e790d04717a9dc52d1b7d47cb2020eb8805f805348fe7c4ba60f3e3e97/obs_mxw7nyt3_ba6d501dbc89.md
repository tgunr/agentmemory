---
type: CommandRun
title: himalaya Gmail envelope list executed via terminal
description: Listed 15 recent email envelopes from Gmail account
resource: agentmemory://observation/obs_mxw7nyt3_ba6d501dbc89
tags: ["himalaya email CLI", "Gmail envelope list", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T19:00:20.343909+00:00
source: agentmemory
session_id: local-c08163e790d04717a9dc52d1b7d47cb2020eb8805f805348fe7c4ba60f3e3e97
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list Gmail email envelopes, returning 15 messages in a table with ID, flags, subject, sender, date, and size. The inbox contains a Kilo Code receipt, several "Re: Hermes Agent" replies from davec@mac.com, and various newsletters and digests. The command completed successfully in 995ms with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2&>1 | head -40
- Status: ok, no error, duration 995ms
- Task ID: cron:4146a8cc1cca:a89df19fdf41429ebed3730f6aa2f24b
- Most recent email: ID 114809 "Your receipt from Kilo Code #2133-2168" from Kilo Code, 2026-12-20 18:32+00:00, 123.54 KiB
- Multiple "Re: Hermes Agent" emails from davec@mac.com across different dates
- Other senders include Nextdoor, History, Quora, Microsoft Rewards, VoIP.ms

## Concepts
- himalaya email CLI
- Gmail envelope list
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
