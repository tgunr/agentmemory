---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: Terminal command listing 25 email headers from Gmail account
resource: agentmemory://observation/obs_my34ae4f_51a8c29869ec
tags: ["himalaya CLI", "Gmail envelope list", "email client command line", "commandrun"]
timestamp: 2026-12-25T15:00:11.391652+00:00
source: agentmemory
session_id: local-1efa1d2687ae591f2082b86e96620b93423d6eb53845744f0067feca3a3be167
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list Gmail email envelopes, successfully returning 25 headers sorted by date. The output included email IDs, flags, subjects, senders, timestamps, and sizes, completing in 1715ms with no errors.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | head -60
- Tool: terminal; duration: 1715ms; status: ok; is_error: false
- Returned 25 email envelopes (IDs 115027-115044) with flags, subjects, senders, dates, and sizes
- Sample subjects include VoIP.ms Low Balance, Merry Christmas from Procolored, multiple Re: Hermes Agent threads, and Quora Digest items

## Concepts
- himalaya CLI
- Gmail envelope list
- email client command line

_Importance: 2 · Confidence: 1_
