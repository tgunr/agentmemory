---
type: CommandRun
title: Himalaya email envelope list via terminal
description: Listed page 2 of email envelopes using himalaya CLI
resource: agentmemory://observation/obs_mxwkjld3_d11082d36188
tags: ["himalaya CLI", "email envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T01:00:51.303289+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes (page 2, page size 30) for the default account, outputting a truncated table of message metadata from December 20, 2026. The command succeeded in 1044 ms with no error. The output includes cron job notifications, newsletters, and promotional emails.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account default --page 2 --page-size 30 2>&1 | cut -c1-200
- Tool: terminal, status ok, duration 1044 ms, task_id cron:4146a8cc1cca:657df174ac9d419bb680510c2a79bee6
- Output truncated after envelope ID 369775; visible emails dated 2026-12-20 from senders including Harbor Freight, KSGadgets, davec@carltontc.com, Valerie at ReciMe, BackerHome, Kickstarter Pledges, Tangle, Medium Daily Digest, The 713 Morning, Kickstargogo, Internxt
- Table columns: ID, FLAGS, SUBJECT, FROM, DATE; message sizes shown in rightmost column

## Concepts
- himalaya CLI
- email envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
