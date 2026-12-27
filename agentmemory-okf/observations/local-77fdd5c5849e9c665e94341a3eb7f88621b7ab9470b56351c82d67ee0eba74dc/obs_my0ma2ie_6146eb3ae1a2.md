---
type: CommandRun
title: List email envelopes via himalaya CLI
description: Routine inbox listing for default account
resource: agentmemory://observation/obs_my0ma2ie_6146eb3ae1a2
tags: ["email CLI", "himalaya", "inbox listing", "commandrun"]
timestamp: 2026-12-23T21:00:30.902933+00:00
source: agentmemory
session_id: local-77fdd5c5849e9c665e94341a3eb7f88621b7ab9470b56351c82d67ee0eba74dc
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list the 80 most recent email envelopes for the default account. Output shows a mix of personal, financial, marketing, and newsletter senders all dated 2026-12-23, with one starred message from davec@carltontc.com. This is a routine inbox inspection with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -s 80
- Account: default
- Listed up to 80 most recent envelopes, output truncated
- One starred email from davec@carltontc.com dated 2026-12-23 15:00-06:00
- All envelopes dated around 2026-12-23
- Senders include USAA, Trending on Nextdoor, The Halo Team, samhouston@smarthub.coop, Kickstarter Pledges, PlantSnap, TurboTax Monthly, Amazon.com, ecobee, Robinhood, and others
- No errors; status ok

## Concepts
- email CLI
- himalaya
- inbox listing

_Importance: 2 · Confidence: 1_
