---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Terminal command listing 15 recent Gmail messages
resource: agentmemory://observation/obs_mxu8ytwc_02a6302ca2a8
tags: ["himalaya CLI", "email envelope listing", "Gmail IMAP", "commandrun"]
timestamp: 2026-12-19T10:01:14.460776+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to list the 15 most recent Gmail email envelopes. The command completed successfully in 1.25 seconds with exit code 0, returning a table of message metadata including IDs, subjects, senders, dates, and sizes. The inbox contains a mix of personal correspondence (Hermes Agent threads), billing notifications, and newsletter digests.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Tool: terminal, duration: 1249 ms, exit code: 0, status: ok
- Returned 15 email envelopes from Gmail account
- Latest message ID 114739 from Quora Digest dated 2026-12-19 09:35+00:00
- Multiple "Re: Hermes Agent" threads from davec@mac.com
- Shopify Billing and TypeSafe AI notification emails present

## Concepts
- himalaya CLI
- email envelope listing
- Gmail IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
