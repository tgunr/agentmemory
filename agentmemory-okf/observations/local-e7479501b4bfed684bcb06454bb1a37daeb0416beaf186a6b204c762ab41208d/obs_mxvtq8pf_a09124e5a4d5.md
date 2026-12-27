---
type: CommandRun
title: himalaya envelope list shows Gmail inbox
description: Terminal command listing recent email envelopes from Gmail account
resource: agentmemory://observation/obs_mxvtq8pf_a09124e5a4d5
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal email client", "commandrun"]
timestamp: 2026-12-20T12:30:11.856002+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 2
confidence: 1
---
# Summary

The terminal executed himalaya to list recent email envelopes from a Gmail account. The output reveals an active "Re: Hermes Agent" email thread from davec@mac.com spanning December 19-20, 2026, alongside promotional and digest emails. The command completed successfully with all messages marked with the * flag.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15
- Returned 16 envelope rows with message IDs 114780 through 114795
- Most messages are "Re: Hermes Agent" thread emails from davec@mac.com dated 2026-12-19 to 2026-12-20
- Other senders include Harvey Tools and Quora Digest
- All messages carry the * flag; sizes range from ~8.47 KiB to ~106.86 KiB
- Exit code 0, no errors

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal email client

_Importance: 2 · Confidence: 1_
