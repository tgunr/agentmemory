---
type: CommandRun
title: Playwright script scraped Amazon order history
description: Ran headless Chromium with stored cookies to search Amazon orders for "computer"
resource: agentmemory://observation/obs_my1gxxme_13f386981c56
tags: ["Playwright automation", "web scraping", "Amazon order history", "cookie authentication", "headless browser", "commandrun"]
timestamp: 2026-12-24T11:18:52.790954+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A headless Playwright browser authenticated with saved Amazon cookies scraped the your-orders search page for "computer", printing 100 matching orders with item names and order dates. The command completed successfully with no errors, demonstrating cookie-based session reuse for order-history extraction.

## Facts
- Executed a Python Playwright script via terminal (duration 6441ms, status ok, no error)
- Loaded session cookies from /tmp/amazon_cookies.json into a headless Chromium context
- Navigated to https://www.amazon.com/your-orders/search/?opt=ab&search=computer with a custom Chrome user agent and en-US locale
- Page reported 100 orders matching "computer"
- Extracted order details including dates (Dec 21 2026 back to Jan 11 2026) and items such as iMac LCD adhesive tape, 512GB SATA SSD, Apple Magic Keyboard, reading glasses, Bluetooth mouse, and Cat 6 ethernet cables

## Concepts
- Playwright automation
- web scraping
- Amazon order history
- cookie authentication
- headless browser

## Files
- `/tmp/amazon_cookies.json`

_Importance: 5 · Confidence: 1_
