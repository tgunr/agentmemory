---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: Terminal command listing 25 recent Gmail messages with himalaya envelope list
resource: agentmemory://observation/obs_mxxxthjz_6f300f6929e1
tags: ["himalaya CLI", "email client", "Gmail", "terminal command", "commandrun"]
timestamp: 2026-12-22T00:00:14.111382+00:00
source: agentmemory
session_id: local-719207c40e3ef7df69080bb0604cab34a8e84f5fdc3c06b0f3b712a5667619fe
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list the 25 most recent Gmail messages using the himalaya email CLI client. The command completed successfully in 879ms and returned a formatted table showing email IDs, flags, subjects, senders, dates, and sizes. Multiple emails relate to "Hermes Agent" from davec@mac.com, alongside various newsletters and notifications.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 25
- Task ID: cron:4146a8cc1cca:21ae8cc0dddf4fbdafe8f6e74f91d999
- Command duration: 879ms, status: ok, no error
- Output shows emails ID 114855-114872 from senders including davec@mac.com, WebCatalog, MyMiniFactory, Quora Digest, Starlink, Google AI Studio, Nextdoor, and Link
- Several emails are flagged with asterisk (*) in FLAGS column
- Dates range from 2026-12-21 10:16-08:00 to 2026-12-21 22:47+00:00

## Concepts
- himalaya CLI
- email client
- Gmail
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
