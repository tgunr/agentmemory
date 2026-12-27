---
type: CommandRun
title: Headless probe of Amazon order history page
description: Executed /tmp/amazon_probe2.py via the amazon-access venv to load Amazon orders in headless mode
resource: agentmemory://observation/obs_my1gsxwb_11f48aa137e2
tags: ["headless browser automation", "web scraping probe", "Amazon order history page", "user agent customization", "browser automation", "commandrun"]
timestamp: 2026-12-24T11:14:59.867830+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A headless browser probe was run against Amazon's order history page using a custom Python script and a Chrome-like user agent. The page loaded successfully with the expected "Your Orders" title, though the captured text only exposed navigation and accessibility markup so far. This suggests the probe is checking page reachability and structure for automation or scraping purposes.

## Facts
- Command used ~/.venvs/amazon-access/bin/python /tmp/amazon_probe2.py with a Chrome/131.0.0.0 macOS user agent containing "Agent/hermes" and headless flag; output piped through head -20
- Target URL was https://www.amazon.com/gp/css/order-history?ref_=nav_orders_first
- Page reached within 2 seconds with title "Your Orders"
- Extracted text began with navigation/accessibility content: "Skip to Main content", "Keyboard shortcuts", "Search", "Cart", and keyboard shortcut hints (opt+/, shift+opt+/C)
- Exit code 0 with no error; total duration ~4970ms

## Concepts
- headless browser automation
- web scraping probe
- Amazon order history page
- user agent customization
- browser automation

## Files
- `/tmp/amazon_probe2.py`

_Importance: 5 · Confidence: 1_
