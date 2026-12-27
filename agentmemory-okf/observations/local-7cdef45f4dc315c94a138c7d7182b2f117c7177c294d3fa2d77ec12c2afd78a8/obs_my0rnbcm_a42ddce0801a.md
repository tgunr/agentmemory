---
type: CommandRun
title: Himalaya email envelope list (filtered)
description: Cron-triggered email inbox check with sender filtering
resource: agentmemory://observation/obs_my0rnbcm_a42ddce0801a
tags: ["email triage", "Himalaya CLI", "cron automation", "commandrun"]
timestamp: 2026-12-23T23:30:46.966066+00:00
source: agentmemory
session_id: local-7cdef45f4dc315c94a138c7d7182b2f117c7177c294d3fa2d77ec12c2afd78a8
importance: 2
confidence: 1
---
# Summary

A cron-triggered terminal command listed recent email envelopes from the default Himalaya account, filtering out ~40 known low-priority senders. The remaining inbox shows financial alerts, shipping updates, subscription orders, and authentication codes. Output was truncated mid-listing.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 120 with grep filter excluding ~40 known senders
- Output truncated after showing ~13 emails
- Notable emails: USAA debit alert (ID 370102), Halo Collar return received (IDs 370100, 370085), Sam Houston bills available (ID 370099), TikTok Shop subscription order upcoming (ID 370092), Amazon delivered automotive item (ID 370091)
- X verification codes received: 038332 (IDs 370053, 370052) and 991698 (IDs 370051, 370049)
- Other emails: "Two brothers and a guitar" from Tom Bills (ID 370073), "MERRY CHRISTMAS TO ALL!" from We the People Convention (ID 370069)
- Command completed successfully with no error, duration 1411ms

## Concepts
- email triage
- Himalaya CLI
- cron automation

_Importance: 2 · Confidence: 1_
