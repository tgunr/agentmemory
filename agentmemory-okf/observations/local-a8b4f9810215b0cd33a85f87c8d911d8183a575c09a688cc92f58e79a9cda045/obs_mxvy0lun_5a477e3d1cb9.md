---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page size 25
resource: agentmemory://observation/obs_mxvy0lun_5a477e3d1cb9
tags: ["himalaya email CLI", "Gmail envelope listing", "email thread", "commandrun"]
timestamp: 2026-12-20T14:30:13.915466+00:00
source: agentmemory
session_id: local-a8b4f9810215b0cd33a85f87c8d911d8183a575c09a688cc92f58e79a9cda045
importance: 3
confidence: 1
---
# Summary

The user executed the himalaya email CLI to list envelopes from their Gmail account. The output shows an active "Re: Hermes Agent" email thread from davec@mac.com along with various newsletters and notifications. This was a read-only email inspection with no file modifications.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | tail -40
- Output displays a table of recent email envelopes with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple messages in a "Re: Hermes Agent" thread from davec@mac.com dated 2026-12-19 to 2026-12-20
- Other senders include Microsoft Rewards, VoIP.ms, Quora Digest, and Harvey Tools
- All listed messages carry the "*" flag
- Message sizes range from roughly 3.79 KiB to 106.86 KiB

## Concepts
- himalaya email CLI
- Gmail envelope listing
- email thread

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
