---
type: CommandRun
title: Listed Gmail sender frequency from 150 envelopes
description: himalaya envelope list --account gmail --page-size 150
resource: agentmemory://observation/obs_my1r0ba2_f1af4de74cd2
tags: ["email triage", "sender frequency", "himalaya CLI", "commandrun"]
timestamp: 2026-12-24T16:00:39.962034+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 2
confidence: 1
---
# Summary

The command retrieved up to 150 Gmail envelopes and counted unique sender values. davec@mac.com dominated the sample with 54 messages, followed by Quora Digest with 22; all other senders appeared 8 or fewer times.

## Facts
- Sender counts: 54 davec@mac.com, 22 Quora Digest, 8 Google Payments, 6 VoIP.ms, 6 Quora Suggested Spaces, 6 MyMiniFactory, 5 Ground News, 4 Atomm, 3 Plex, 3 Makera, 3 Google Cloud Platform, Firebase, and APIs, 2 Trending on Nextdoor, 2 Shopify Billing, 2 Ollama, 2 Nextdoor Local News, 2 Microsoft Rewards, 2 Link.
- 19 senders had one message each: fduncanh, WebCatalog, Inc., TurnKey GNU/Linux, Thingiverse, The Termly Team, Starlink, Shapr3D, Maker Forums, Kilo Code, Kilo, Internxt, Harvey Tools, Grok Bot, Google Notifications, Google AI Studio, FROM, CTC Phone System, Brilliant, and Alerts in Northridge.
- Command parsed the fourth pipe-delimited field, then sorted and counted unique sender values.

## Concepts
- email triage
- sender frequency
- himalaya CLI

_Importance: 2 · Confidence: 1_
