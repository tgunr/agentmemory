---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Cron task cron:4146a8cc1cca:c726a9a0ea114d2cb08aec5c4a40cee6
resource: agentmemory://observation/obs_mxwzj92a_55df6e11eca5
tags: ["himalaya email CLI", "Gmail envelope listing", "cron task", "commandrun"]
timestamp: 2026-12-21T08:00:29.602780+00:00
source: agentmemory
session_id: local-687dd32dc7565f01674a92a53f9cd4c5fbcf8a1d2524036532986551ce116001
importance: 3
confidence: 1
---
# Summary

A cron task executed the himalaya email CLI to list recent Gmail envelopes, piping output through tail -40. The command succeeded and returned a formatted table of recent emails, including messages from Tailscale, Quora, Nextdoor, MyMiniFactory, and a thread of "Re: Hermes Agent" messages from davec@mac.com dated December 20-21, 2026.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | tail -40
- Command completed successfully (status: ok, duration: 16889 ms, no error)
- Output table shows emails with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Notable subjects include "Welcome to Tailscale!", multiple "Re: Hermes Agent" from davec@mac.com, Quora Digest, Nextdoor Local News, MyMiniFactory WINTER SALE
- Message dates range from 2026-12-20 to 2026-12-21 07:28+00:00

## Concepts
- himalaya email CLI
- Gmail envelope listing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
