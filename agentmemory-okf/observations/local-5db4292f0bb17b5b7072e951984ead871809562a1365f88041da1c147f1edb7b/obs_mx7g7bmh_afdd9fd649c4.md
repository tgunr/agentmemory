---
type: CommandRun
title: Run triage parse-all verification script
description: python3 /tmp/hermes-verify-triage-parseall.py
resource: agentmemory://observation/obs_mx7g7bmh_afdd9fd649c4
tags: ["email triage", "parse-all verification", "commandrun"]
timestamp: 2026-12-03T11:05:05.945546+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

Ran the triage parse-all verification script against the email dataset. It reported 1166 empty-sender items and 858 individual-looking senders, then enumerated parsed messages including sender/subject details for review.

## Facts
- Script completed successfully in 1582 ms with no error
- Parsed 1166 empty-sender items
- Identified 858 individual-looking senders
- Output lists parsed emails with id, mailbox, read flag, sender, and subject

## Concepts
- email triage
- parse-all verification

## Files
- `/tmp/hermes-verify-triage-parseall.py`

_Importance: 4 · Confidence: 1_
