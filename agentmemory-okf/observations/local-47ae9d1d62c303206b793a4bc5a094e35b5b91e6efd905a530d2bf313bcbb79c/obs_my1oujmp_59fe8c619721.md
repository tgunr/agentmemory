---
type: CommandRun
title: Listed Gmail inbox via himalaya (20 envelopes)
description: Recent 20 messages from account gmail, IDs 114975-114992
resource: agentmemory://observation/obs_my1oujmp_59fe8c619721
tags: ["himalaya CLI", "email triage", "Gmail inbox", "commandrun"]
timestamp: 2026-12-24T15:00:11.617953+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 2
confidence: 1
---
# Summary

Ran himalaya to fetch the 20 most recent Gmail envelopes. Inbox shows a mix of marketing/promotional mail, service notifications, and an active "Hermes Agent" reply thread from davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20
- Latest message 114992: "🎁 Last-minute gift! Save 20% on Brilliant" from Brilliant, 2026-12-24 14:37 UTC
- Several unread (*) items: Google Maps T-Mobile store, VoIP.ms low balance, Makera Christmas sale, Quora Digest x2, MyMiniFactory offer, Plex new sign-in, Grok Bot trial
- Multiple "Re: Hermes Agent" replies from davec@mac.com (IDs 114976, 114978, 114979, 114981, 114983, 114985-114988)
- No errors; output truncated after ~20 rows

## Concepts
- himalaya CLI
- email triage
- Gmail inbox

_Importance: 2 · Confidence: 1_
