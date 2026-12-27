---
type: CommandRun
title: Himalaya email envelope list (20 recent)
description: Routine inbox check via himalaya CLI on default account
resource: agentmemory://observation/obs_mxysw93f_75cc41ad568e
tags: ["himalaya CLI", "email triage", "commandrun"]
timestamp: 2026-12-22T14:30:11.211001+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 2
confidence: 1
---
# Summary

Ran a routine inbox listing via himalaya on the default account, retrieving the 20 newest envelopes. The inbox is dominated by newsletters and promos, with a few operational cron reports and a Robinhood transfer confirmation standing out.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 20
- Returned 20 most recent envelopes, IDs 369943-369959, dated 2026-12-22
- Notable: cron job reports from davec@carltontc.com (syncoid-runner beta/design, rpool/ROOT/pve-1, anacron daily)
- Notable: Robinhood transfer to individual account completed
- Notable: USPS Informed Delivery daily digest (352.53 KiB)
- Remaining entries are marketing/newsletter emails (Harbor Freight, Snapmaker, TuneFab, Kickstarter, Medium, Tangle, etc.)

## Concepts
- himalaya CLI
- email triage

_Importance: 2 · Confidence: 1_
