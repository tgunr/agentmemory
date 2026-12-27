---
type: CommandRun
title: Playwright script scraped Amazon orders page for "computer"
description: Headless Chromium with saved cookies found 2 order-cards
resource: agentmemory://observation/obs_my1gxncs_3031fcb692bd
tags: ["Playwright browser automation", "Amazon order scraping", "headless Chromium", "cookie authentication", "commandrun"]
timestamp: 2026-12-24T11:18:39.484688+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A headless Playwright script authenticated using saved Amazon cookies and searched the your-orders page for "computer". The page loaded successfully with title "Your Orders" and the HTML contained 2 order-card elements, indicating order data is reachable through this automated path.

## Facts
- Command completed in 7232ms with exit code 0 and no error
- Used ~/.venvs/amazon-access/bin/python with Playwright sync API in headless Chromium
- Loaded session cookies from /tmp/amazon_cookies.json
- Navigated to https://www.amazon.com/your-orders/search/?opt=ab&search=computer
- User agent set to Chrome/131 on macOS with Agent/hermes suffix
- Page title was "Your Orders"; HTML contained "order-card" 2 times and "ordersContainer" 0 times
- Task ID: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
- Heredoc script execution was flagged but auto-approved via saved 'always' approval

## Concepts
- Playwright browser automation
- Amazon order scraping
- headless Chromium
- cookie authentication

## Files
- `/tmp/amazon_cookies.json`

_Importance: 5 · Confidence: 1_
