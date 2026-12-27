---
type: CommandRun
title: Cron: List recent emails for default and gmail accounts
description: Himalaya envelope list across two mail accounts, page size 80
resource: agentmemory://observation/obs_my107oe9_39fdef3761d9
tags: ["email triage", "Himalaya CLI", "cron automation", "commandrun"]
timestamp: 2026-12-24T03:30:33.921050+00:00
source: agentmemory
session_id: local-cd7219e5aa0adf334ea9eca0dc5f5c401b9f3e405482ab822103f6c2cbc90be9
importance: 2
confidence: 1
---
# Summary

A scheduled cron job fetched up to 80 recent email envelopes from both the default and gmail Himalaya accounts. The default inbox shows a large batch of mostly promotional/marketing and transactional messages plus several recurring emails from davec@carltontc.com. The gmail portion was cut off in the captured output.

## Facts
- Command ran via cron task 4146a8cc1cca, completed in ~2.4s with status ok
- default account returned ~35+ envelopes dated 2026-12-23 to 2026-12-24 from senders including davec@carltontc.com (recurring), ACME DOLL, Beamer for Mac, Softorino, Houston Chronicle, Robinhood, USAA, Cornell Lab, Onefinity CNC Forum, TSC Store Card, Ezee Fiber, Setapp, ROCKLER, Military Star, Anova Culinary, IDC Woodcraft, Nextdoor, Halo Team, samhouston@smarthub.coop, Kickstarter, PlantSnap, The Kids Guide, TurboTax, Band-in-a-Box, KSGadgets, TikTok Shop, Amazon, Brian Roemmele, ecobee, and more
- Output was truncated before gmail account section completed

## Concepts
- email triage
- Himalaya CLI
- cron automation

_Importance: 2 · Confidence: 1_
