---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: terminal command enumerated 15 recent Gmail message headers
resource: agentmemory://observation/obs_mxw5injm_76b41440e8c2
tags: ["himalaya CLI", "Gmail envelope listing", "email headers", "commandrun"]
timestamp: 2026-12-20T18:00:13.234179+00:00
source: agentmemory
session_id: local-5e0e7b567c5ee88ecbb7b6ecb1a0a945d56053c2b74b821e8c5b94fb3e7f6316
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list the 15 most recent email envelopes from a Gmail account. The command returned a table of message metadata including IDs, flags, subjects, senders, dates, and sizes. Several messages relate to "Hermes Agent" correspondence from davec@mac.com on 2026-12-20.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail -s 15 2&>1
- Tool: terminal, status: ok, duration: 764ms, no error
- Task ID: cron:4146a8cc1cca:a7da2d5fc6774e1dba1d8f0394a5c730
- Retrieved 15 email envelopes from Gmail with IDs 114795-114807
- Multiple messages with subject "Re: Hermes Agent" from davec@mac.com
- Other senders include Quora, Microsoft Rewards, VoIP.ms, Nextdoor, and History

## Concepts
- himalaya CLI
- Gmail envelope listing
- email headers

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
