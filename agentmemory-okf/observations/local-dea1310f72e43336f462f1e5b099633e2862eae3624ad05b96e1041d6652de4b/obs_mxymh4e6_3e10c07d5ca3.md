---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page-size 15
resource: agentmemory://observation/obs_mxymh4e6_3e10c07d5ca3
tags: ["himalaya CLI", "email envelope listing", "Gmail IMAP", "commandrun"]
timestamp: 2026-12-22T11:30:27.582743+00:00
source: agentmemory
session_id: local-dea1310f72e43336f462f1e5b099633e2862eae3624ad05b96e1041d6652de4b
importance: 3
confidence: 1
---
# Summary

A terminal command listed 15 Gmail envelope summaries using the himalaya CLI mail client. The output displayed message IDs, flags, subjects, senders, dates, and sizes without errors. This appears to be a routine mail synchronization or inspection task.

## Facts
- Command: export PATH=/opt/homebrew/bin:$PATH; himalaya envelope list --account gmail --page-size 15 2>&1 | head -40
- Exit code 0, duration 754ms, no errors
- 15 emails listed with IDs ranging from 114855 to 114892
- Senders include davec@mac.com, Quora Digest, Ground News, WebCatalog, Starlink, Google AI Studio, Nextdoor Local News, Link
- Message flags column shows asterisk (*) for several messages

## Concepts
- himalaya CLI
- email envelope listing
- Gmail IMAP

_Importance: 3 · Confidence: 1_
