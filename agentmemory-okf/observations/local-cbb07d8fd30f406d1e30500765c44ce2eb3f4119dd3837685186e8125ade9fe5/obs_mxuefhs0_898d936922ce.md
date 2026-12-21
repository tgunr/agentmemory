---
type: FileRead
title: Read Amazon account access recommendation document
description: Task t_8c9c784f research on agent access to personal Amazon.com orders/checkout
resource: agentmemory://observation/obs_mxuefhs0_898d936922ce
tags: ["Playwright browser automation", "human-in-the-loop", "dedicated persistent browser profile", "Amazon SP-API", "consumer web automation", "MFA/OTP handoff", "fileread"]
timestamp: 2026-12-19T12:34:09.984037+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 6
confidence: 1
---
# Summary

The agent read a research recommendation (RECOMMENDATION.md) for task t_8c9c784f concerning agent access to a personal Amazon.com account for reading past orders and placing orders. The document recommends Playwright-driven browser automation with a dedicated persistent profile on the user's machine, human-in-the-loop confirmation for any commitment, Amazon's data export for read-only history backfill, and explicit rejection of all official Amazon APIs (SP-API, Product Advertising API, Amazon Pay) since no consumer ordering API exists.

## Facts
- Tool: read_file on /home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md
- Tool call ID: call_8aa00ef4134c12ceb47acd57; task ID: c4e37d0a-851b-49ec-afc9-c31973de716a; status ok, no error
- Recommendation: deterministic browser automation (Playwright, headed, dedicated persistent profile) on the user's own machine
- Human-in-the-loop handoff required for challenges and commitments (cart/checkout/Place your order)
- History backfill via Amazon "Request Your Data" / Privacy Central ZIP export, not scraping
- No official consumer API exists for orders/checkout; SP-API, Product Advertising API, and Amazon Pay all rejected as unsuitable
- Session persistence via launchPersistentContext(user_data_dir=...); one browser process per profile directory
- MFA/OTP/CAPTCHA: hand off to user, never automate; surface user_action_required

## Concepts
- Playwright browser automation
- human-in-the-loop
- dedicated persistent browser profile
- Amazon SP-API
- consumer web automation
- MFA/OTP handoff

## Files
- `/home/davec/.hermes/kanban/attachments/t_8c9c784f/RECOMMENDATION.md`

_Importance: 6 · Confidence: 1_
