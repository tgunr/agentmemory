---
type: CommandRun
title: Listed Gmail mailbox envelopes with himalaya CLI
description: Terminal command ran successfully in 721 ms and returned a truncated table of recent email headers.
resource: agentmemory://observation/obs_my1kk7jk_d95939caf5e8
tags: ["himalaya CLI", "email envelope listing", "Gmail account", "terminal command", "commandrun"]
timestamp: 2026-12-24T13:00:10.928678+00:00
source: agentmemory
session_id: local-02e8c57b72bc915f60d711f17c8d003e3ad171c3df3cd35c6382d4041fef12c5
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list recent Gmail envelope headers. The output is a table of message IDs, flags, subjects, senders, dates, and sizes, giving a quick overview of inbox activity without opening messages.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2>&1 | head -40
- Tool status was ok with no error; output was truncated after message ID 114973.
- Newest message ID 114985 is "Re: Hermes Agent" from davec@mac.com dated 2026-12-24 05:30-06:00, size 9.15 KiB.
- Other recent entries include Quora Digests, a MyMiniFactory store-credit promotion, a Plex sign-in alert, and a Grok Bot free-trial promotion, many marked with the * flag.

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account
- terminal command

_Importance: 2 · Confidence: 1_
