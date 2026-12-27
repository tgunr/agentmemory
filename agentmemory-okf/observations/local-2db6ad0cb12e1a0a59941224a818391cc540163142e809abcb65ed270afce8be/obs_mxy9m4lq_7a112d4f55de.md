---
type: CommandRun
title: himalaya gmail envelope list via terminal
description: Cron task listed recent Gmail email headers using himalaya CLI
resource: agentmemory://observation/obs_mxy9m4lq_7a112d4f55de
tags: ["himalaya email CLI", "Gmail envelope listing", "cron scheduled task", "commandrun"]
timestamp: 2026-12-22T05:30:26.126326+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to list Gmail envelopes for the gmail account with page size 60, showing the last 45 lines. The command completed successfully in 892ms with no errors. The output shows recent emails from 2026-12-21 including newsletters, payment notifications, and multiple "Re: Hermes Agent" threads from davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 2&>1 | tail -45
- Tool: terminal, status: ok, no error, duration: 892ms
- Task ID: cron:4146a8cc1cca:f1eccc623ba749e79ade218f6f62e4d2
- Output is a table of email envelopes: ID, flag, subject, sender, date, size
- Sample senders include Quora Digest, Starlink, Google AI Studio, Nextdoor, Link, Google Payments, and davec@mac.com (Hermes Agent threads)
- Message IDs range from ~114847 to 114864, dated 2026-12-21

## Concepts
- himalaya email CLI
- Gmail envelope listing
- cron scheduled task

_Importance: 3 · Confidence: 1_
