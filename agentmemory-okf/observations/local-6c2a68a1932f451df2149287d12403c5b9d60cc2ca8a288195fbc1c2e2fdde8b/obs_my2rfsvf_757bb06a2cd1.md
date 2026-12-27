---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list for account gmail, page 2, page size 25
resource: agentmemory://observation/obs_my2rfsvf_757bb06a2cd1
tags: ["himalaya CLI", "email envelope listing", "Gmail API integration", "commandrun"]
timestamp: 2026-12-25T09:00:28.779086+00:00
source: agentmemory
session_id: local-6c2a68a1932f451df2149287d12403c5b9d60cc2ca8a288195fbc1c2e2fdde8b
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list the second page of Gmail envelopes using the himalaya CLI client. The command succeeded in 762ms and returned a table of email headers including IDs, flags, subjects, senders, dates, and sizes from December 24, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page 2 --page-size 25
- Status: ok, duration 762ms, no error
- Task ID: cron:4146a8cc1cca:c8475a2fd8eb48ada2e36f6856aaf6c4
- Tool call ID: call_aa94eb57fbef6b84c4f07fea
- Output table shows emails 115005 through 114990 with subjects including Plex sign-in, Termly Partner Summit, Hermes Agent replies, VEVOR, Nextdoor, Google AI Studio, Google Cloud billing, Brilliant, T-Mobile, VoIP.ms
- Messages have flag status (asterisk or blank), sender, date, and size columns; dates are from 2026-12-24 across multiple timezones

## Concepts
- himalaya CLI
- email envelope listing
- Gmail API integration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
