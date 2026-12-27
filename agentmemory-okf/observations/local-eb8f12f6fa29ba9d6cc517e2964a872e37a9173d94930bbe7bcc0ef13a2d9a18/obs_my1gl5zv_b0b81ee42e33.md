---
type: CommandRun
title: Browser exec to Amazon order history failed
description: Cloud browser automation attempted to open Amazon order history; real profile unavailable
resource: agentmemory://observation/obs_my1gl5zv_b0b81ee42e33
tags: ["browser automation", "cloud browser / browser-use", "real profile limitation", "JavaScript evaluation", "commandrun"]
timestamp: 2026-12-24T11:08:57.115143+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent tried to open the Amazon order history page in a cloud browser. The tab opened but evaluating page content failed, so no order data was retrieved. The session ran with a fresh browser profile rather than the user's logged-in browser.

## Facts
- Attempted to open https://www.amazon.com/gp/css/order-history?ref_=nav_orders_first in a new cloud browser tab (tab id 6F7ADFA5D6B53E7F2AFD79D3655CAFC7).
- Tool exited with code 1 and a traceback during JavaScript evaluation (js call) after new_tab and wait_for_load; no page content was returned.
- Real profile unavailable: default browser is not a supported Chromium browser (Chrome, Edge, Brave, Brave Origin, or Chromium), so a fresh browser without the user's logins was used instead.
- No local GUI; a live browser URL must be shared with the user if needed.

## Concepts
- browser automation
- cloud browser / browser-use
- real profile limitation
- JavaScript evaluation

## Files
- `/home/davec/.hermes/cache/browser-use/workspace/local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18`
- `/home/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 3 · Confidence: 1_
