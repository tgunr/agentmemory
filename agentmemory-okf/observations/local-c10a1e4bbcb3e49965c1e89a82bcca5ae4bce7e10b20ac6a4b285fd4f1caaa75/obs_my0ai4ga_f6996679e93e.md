---
type: CommandRun
title: Read two emails via himalaya CLI
description: Cron task read messages 370073 and 370072 from the default account
resource: agentmemory://observation/obs_my0ai4ga_f6996679e93e
tags: ["himalaya email CLI", "mail message read", "quoted-printable encoding", "cron job", "commandrun"]
timestamp: 2026-12-23T15:30:51.274890+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 2
confidence: 1
---
# Summary

A cron-triggered task used the himalaya mail CLI to read two inbox messages for the default account. Output showed the beginnings of a Lutherie newsletter about two brothers and a guitar, plus a Quora suggested-spaces email.

## Facts
- Command ran /opt/homebrew/bin/himalaya message read --account default 370073 and 370072, piped through head -30 and head -15
- Message 370073: From Tom Bills <tom@theartoflutherie.com>, To Dave Carlton <davec@mac.com>, Subject "Two brothers and a guitar", dated Wed, 23 Dec 2026 15:21:18 +0000, text/plain quoted-printable 6.59 KiB
- Message 370072: From Quora Suggested Spaces <newzen-space@quora.com>, To davec@mac.com, Subject "Is there an actor who lost a multi-million dollar deal with one sentence?", dated Wed, 23 Dec 2026 15:14:33 +0000, text/plain quoted-printable 3.33 KiB
- Command exited 0; output truncated to the first lines of each email body

## Concepts
- himalaya email CLI
- mail message read
- quoted-printable encoding
- cron job

_Importance: 2 · Confidence: 1_
