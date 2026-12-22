---
type: CommandRun
title: Listed Gmail envelopes with himalaya CLI
description: Cron task queried the gmail account for the latest 15 messages
resource: agentmemory://observation/obs_mxxej03c_1e0c29b04ddf
tags: ["Himalaya CLI", "email envelope listing", "Gmail account via command line", "cron job", "commandrun"]
timestamp: 2026-12-21T15:00:12.216480+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 2
confidence: 1
---
# Summary

The cron job used the Himalaya mail CLI to list recent Gmail envelopes, returning 15 messages. The listing surfaced mostly routine notifications plus a few account and developer-related emails. This gives a snapshot of the mailbox without opening any message bodies.

## Facts
- Command ran /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 with exit code 0.
- Most recent email ID 114840: Quora Digest, "Why is 'mother' spelled differently in the U.S. vs UK?", 2026-12-21 14:55+00:00, 97.66 KiB.
- Google Payments notifications: two "Info updated for Carlton Tech Consulting" messages (IDs 114839, 114838) and two payment receipt messages (IDs 114837, 114836) referencing payment 9806-2782-8454.
- Other mail includes VoIP.ms low balance (114834), Mistral 5 Nano and Flash on Ollama (114828), Internxt Christmas sale (114827), and a Hermes Agent thread from davec@mac.com (114835, 114830, 114829, 114826).
- One email is a GitHub PR notification: Re: [walidboulanouar/freefall] Adds Kilo Code gateway provider (PR #2689) from 姜廷瑞 (ID 114831).
- All listed messages show the starred flag (*) in their FLAGS column.

## Concepts
- Himalaya CLI
- email envelope listing
- Gmail account via command line
- cron job

_Importance: 2 · Confidence: 1_
