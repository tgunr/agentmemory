---
type: CommandRun
title: Himalaya Gmail search for "body deadline" returns 13 envelopes
description: Email CLI search over gmail account matching message bodies for the term "deadline"
resource: agentmemory://observation/obs_mxpq6t3g_cdaa3824db76
tags: ["himalaya email CLI", "Gmail envelope search", "body keyword search", "cron scheduled task", "unread message triage", "commandrun"]
timestamp: 2026-12-16T06:04:29.260866+00:00
source: agentmemory
session_id: local-0b180f65aa0b59ef8dc346ded332378b32330f8e1b4329be472de44dec070be8
importance: 4
confidence: 1
---
# Summary

A scheduled cron job used the Himalaya CLI to search the Gmail account for messages whose body contains the word "deadline". It matched a dense series of 13 unread "Re: Hermes Agent" messages from davec@mac.com sent throughout the evening of 2026-12-15. This suggests an active thread containing deadline-related content that the agent may need to read and act on.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account gmail 'body deadline'
- Exit code 0, no error, duration 1187 ms; run under cron task cron:4146a8cc1cca:011ebc487b3d472abef8fc394a19d6ed
- Returned 13 envelopes, all flagged "*" (unread/flagged), subject "Re: Hermes Agent", sender davec@mac.com
- Envelope IDs: 114555, 114554, 114553, 114552, 114550, 114549, 114547, 114545, 114544, 114543, 114541, 114539, 114538
- Dates span 2026-12-15 16:04-06:00 through 2026-12-15 23:34-06:00, roughly every 30 minutes
- Sizes range 9.73 KiB to 11.96 KiB per message
- The "body" search keyword restricts matching to message body content rather than headers

## Concepts
- himalaya email CLI
- Gmail envelope search
- body keyword search
- cron scheduled task
- unread message triage

_Importance: 4 · Confidence: 1_
