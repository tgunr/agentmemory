---
type: CommandRun
title: Gmail envelope list via himalaya (filtered)
description: Cron task listing recent Gmail inbox, excluding newsletters and promo senders
resource: agentmemory://observation/obs_my0rnmh9_b85aae724b88
tags: ["email triage", "himalaya CLI", "Gmail inbox", "commandrun"]
timestamp: 2026-12-23T23:31:01.389657+00:00
source: agentmemory
session_id: local-7cdef45f4dc315c94a138c7d7182b2f117c7177c294d3fa2d77ec12c2afd78a8
importance: 2
confidence: 1
---
# Summary

Routine cron-driven Gmail inbox triage using himalaya CLI with sender filters. The captured portion shows a mix of alerts, transactional notices, sign-in codes, and promos; the remainder of the listing was truncated.

## Facts
- Command: himalaya envelope list --account gmail --page-size 120, filtered to remove known newsletter/promo senders and "Re: Hermes Agent" threads, head -40
- Result table truncated; visible emails include weather alert (Montgomery County, 2026-12-22), Shapr3D T&C update, WebCatalog sign-in code 650278, Starlink 50% off Christmas promo, Google AI Studio Gemini throughput notice, Link wallet sign-in/verify emails for RESOVANTIS MATERIALS, duplicate Google payment receipts, and removal as Google payments user for DAVID ALAN CARLTON
- All listed envelopes carry "*" flag (unread) with sizes from ~17 KiB to ~106 KiB
- Output was truncated after ~9 visible rows; full list not captured

## Concepts
- email triage
- himalaya CLI
- Gmail inbox

_Importance: 2 · Confidence: 1_
