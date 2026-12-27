---
type: CommandRun
title: Gmail envelope search for messages after 2026-12-22
description: Cron task used himalaya to fetch recent Gmail envelopes
resource: agentmemory://observation/obs_my0spppo_a5f06e645ae5
tags: ["email search", "himalaya CLI", "Gmail envelopes", "commandrun"]
timestamp: 2026-12-24T00:00:38.508313+00:00
source: agentmemory
session_id: local-6e1ce46bf122d1d7c428fe26a6c9fccab7c95abb4a69161dde3b8f77402a72ea
importance: 3
confidence: 1
---
# Summary

A cron job searched Gmail for envelopes after 2026-12-22 using himalaya with a 200-message page size and 300-second timeout. The command succeeded and produced a sender summary dominated by messages from davec@mac.com.

## Facts
- Command ran in /tmp and wrote results to gmail_today.txt
- The search returned 32 lines of himalaya output
- Sender counts included 16 from davec@mac.com, 3 Quora Digest, 2 Atomm, and one each from VoIP.ms, MyMiniFactory, Makera, Kilo, Internxt, and Harvey Tools
- Exit code was 0 with no error

## Concepts
- email search
- himalaya CLI
- Gmail envelopes

## Files
- `/tmp/gmail_today.txt`

_Importance: 3 · Confidence: 1_
