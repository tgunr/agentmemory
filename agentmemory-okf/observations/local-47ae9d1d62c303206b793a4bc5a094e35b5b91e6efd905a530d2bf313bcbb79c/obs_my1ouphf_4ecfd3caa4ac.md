---
type: CommandRun
title: Listed recent Gmail envelopes via Himalaya
description: Cron email triage command returned recent mailbox envelopes
resource: agentmemory://observation/obs_my1ouphf_4ecfd3caa4ac
tags: ["email triage", "Himalaya CLI", "Gmail envelope listing", "cron task", "commandrun"]
timestamp: 2026-12-24T15:00:19.203629+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 3
confidence: 1
---
# Summary

The cron task queried the Gmail account through Himalaya for up to 60 recent envelopes. The command completed successfully and produced a truncated list of recent messages, including notifications, digests, and personal mail.

## Facts
- Command ran successfully with no error in 1022 ms.
- Used /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60.
- Returned recent envelope IDs around 114992 down to 114938, with the displayed output truncated.
- Senders included Brilliant, Google Notifications, VoIP.ms, Makera, davec@mac.com, Quora Digest, MyMiniFactory, Plex, Grok Bot, fduncanh, Ground News, Kilo, Atomm, Internxt, and Harvey Tools.
- Many entries were from davec@mac.com and Quora-related senders.

## Concepts
- email triage
- Himalaya CLI
- Gmail envelope listing
- cron task

_Importance: 3 · Confidence: 1_
