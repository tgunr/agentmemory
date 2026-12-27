---
type: CommandRun
title: List Gmail emails via himalaya CLI
description: Ran himalaya envelope list for gmail account with page-size 200
resource: agentmemory://observation/obs_mxvtqryf_b66840b9f840
tags: ["himalaya CLI", "email envelope listing", "Gmail account", "commandrun"]
timestamp: 2026-12-20T12:30:36.805757+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 3
confidence: 1
---
# Summary

The user listed Gmail emails using the himalaya CLI envelope list command with a page size of 200. The output shows recent emails dominated by a "Re: Hermes Agent" thread from davec@mac.com, along with marketing and digest emails. Output was truncated after approximately 120 lines.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 200, output piped to sed -n '1,120p'
- Output truncated; shows email IDs from 114779 to 114795+
- Table columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" thread emails from davec@mac.com dated 2026-12-19 to 2026-12-20
- Other senders include Harvey Tools and Quora Digest with subjects about holiday deals and questions

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account

_Importance: 3 · Confidence: 1_
