---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Terminal command listing recent Gmail messages with himalaya envelope list
resource: agentmemory://observation/obs_mxwot2m9_9c43f926a76b
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T03:00:12.033691+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to list Gmail email envelopes, returning a formatted table of recent messages. The output shows multiple emails including a "Re: Hermes Agent" thread from davec@mac.com and various newsletters and notifications, confirming the CLI email client is operational for the gmail account.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2&>1 | head -50
- Tool: terminal, status: ok, duration: 751ms
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most recent email ID 114817: "Re: Hermes Agent" from davec@mac.com, 2026-12-20 19:31-06:00, 9.36 KiB
- Multiple "Re: Hermes Agent" thread emails from davec@mac.com appear in the list
- Other senders include Nextdoor Local News, Quora Digest, MyMiniFactory, Kilo Code, Trending on Nextdoor

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

_Importance: 3 · Confidence: 1_
