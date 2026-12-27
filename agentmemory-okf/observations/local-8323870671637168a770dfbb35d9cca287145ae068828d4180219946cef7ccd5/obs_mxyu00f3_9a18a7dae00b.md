---
type: CommandRun
title: List recent emails via himalaya CLI
description: Terminal command to fetch inbox envelopes (page size 70)
resource: agentmemory://observation/obs_mxyu00f3_9a18a7dae00b
tags: ["email inbox triage", "himalaya CLI", "commandrun"]
timestamp: 2026-12-22T15:01:06.207943+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 2
confidence: 1
---
# Summary

Ran himalaya to list recent inbox envelopes. The account has a high volume of daily promotional, newsletter, and transactional mail from retailers, finance, and crowdfunding platforms, plus several messages from davec@carltontc.com. Output was truncated but command succeeded.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 70
- Returned ~70 email envelopes dated 2026-12-22 from various senders
- Notable senders: KSGadgets, Festool USA, Typhur, Harbor Freight, Snapmaker, USPS Informed Delivery, Robinhood, Tractor Supply Company, Kickstarter Pledges, Medium Daily Digest, Houston Chronicle, Readwise, D-Wave, USAA, TikTok Shop, Chase, Public Surplus
- Multiple messages from davec@carltontc.com (IDs 369954, 369953, 369950, 369936-369932)
- Output truncated after ~27 rows; status ok, no error

## Concepts
- email inbox triage
- himalaya CLI

_Importance: 2 · Confidence: 1_
