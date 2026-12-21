---
type: CommandRun
title: List Gmail envelopes via Himalaya email client
description: Terminal command listing 15 recent email envelopes from Gmail account
resource: agentmemory://observation/obs_mxvz36hg_f2ebef26ee09
tags: ["Himalaya email client", "email envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T15:00:13.588204+00:00
source: agentmemory
session_id: local-2e45850c6e6918be38187dd93f01ad0de13a5a09a82de102ce583b8025797c93
importance: 3
confidence: 1
---
# Summary

A terminal command used the Himalaya email client to list 15 recent Gmail envelopes. The command completed successfully with exit code 0 in 685ms, displaying an ASCII table of email headers including IDs, subjects, senders, dates, and sizes. Most emails are replies to "Hermes Agent" from davec@mac.com, alongside Quora Digest, VoIP.ms, Microsoft Rewards, and Harvey Tools messages dated 2026-12-20.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2&>1 | tail -30
- Tool: terminal, exit code: 0, status: ok, duration: 685ms
- Account: gmail, page size: 15 emails displayed
- Email subjects include: Re: Hermes Agent (multiple from davec@mac.com), Quora Digest items, VoIP.ms - Low Balance, Microsoft Rewards, Harvey Tools holiday deals
- Email IDs range from 114789 to 114804, dated 2026-12-20
- No errors returned; output rendered as ASCII table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- Himalaya email client
- email envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
