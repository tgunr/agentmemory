---
type: CommandRun
title: Read SubQ marketing email via himalaya
description: Terminal command read email message 369752 from default account
resource: agentmemory://observation/obs_mxvuvcdc_b01786d496b6
tags: ["himalaya email client", "SaaS free trial expiration", "subscription pricing", "commandrun"]
timestamp: 2026-12-20T13:02:09.502807+00:00
source: agentmemory
session_id: local-5885d6c4c156375d12905f09440756c8fa3cab2cc0e6d973a35cb55368b0f168
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read message 369752, revealing a SubQ marketing email announcing the end of free trials for Savant and Snap on Sunday, Dec 20, 2026, with discounted pay-as-you-go pricing taking effect afterward.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369752, exit code 0
- Email from Subquadratic (hello@subq.ai) to davec@mac.com, subject "SubQ free trial ends Sunday."
- Free trial for Savant and Snap ends midnight PT Sunday, Dec 20, 2026
- After trial, both products are 50% off for a limited time, pay as you go, no subscription
- Savant pricing per 1M tokens: Input $0.10/$0.05, Cached input $0.01/$0.005, Output $0.50/$0.25
- Email body contains HubSpot tracking links

## Concepts
- himalaya email client
- SaaS free trial expiration
- subscription pricing

_Importance: 2 · Confidence: 1_
