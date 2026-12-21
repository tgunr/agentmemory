---
type: FileRead
title: Amazon account access recommendation read
description: Read RECOMMENDATION.md for task t_8c9c784f
resource: agentmemory://observation/obs_mxueco6j_aea063fe2029
tags: ["Playwright browser automation", "Amazon account access", "Human-in-the-loop", "Persistent browser profile", "Consumer API limitations", "fileread"]
timestamp: 2026-12-19T12:31:58.315760+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 7
confidence: 1
---
# Summary

A research recommendation document was read that concludes consumer Amazon account access must use Playwright browser automation rather than official APIs, because no consumer ordering API exists. The chosen architecture uses a dedicated persistent browser profile on the user's machine, with human confirmation for order placement and OTP/CAPTCHA challenges, plus Amazon's data export for historical order backfill.

## Facts
- Tool read_file accessed /home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md
- Task t_8c9c784f researched 2026-12-19 for reading past orders and placing orders on one personal Amazon.com account
- Chosen approach: Playwright headed browser automation with dedicated persistent profile on user's machine
- Human-in-the-loop required for challenges and commitments; agent never stores passwords or handles OTP/CAPTCHA
- Amazon "Request Your Data" export used for read-only order history backfill
- No official consumer API exists for Amazon orders/checkout; SP-API is seller-only, Product Advertising API deprecated 2026-08-10

## Concepts
- Playwright browser automation
- Amazon account access
- Human-in-the-loop
- Persistent browser profile
- Consumer API limitations

## Files
- `/home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md`

_Importance: 7 · Confidence: 1_
