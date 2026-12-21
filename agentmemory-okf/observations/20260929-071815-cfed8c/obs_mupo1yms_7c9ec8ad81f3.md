---
type: FileRead
title: eBay anti-bot scraping notes retrieved via skill view
description: web-scraping skill view of references/ebay-anti-bot-notes.md
resource: agentmemory://observation/obs_mupo1yms_7c9ec8ad81f3
tags: ["web scraping", "eBay anti-bot detection", "HTTP 403", "Playwright browser automation", "mDNS Bonjour", "fileread"]
timestamp: 2026-10-01T15:05:36.912924+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

A skill_view read retrieved reference notes documenting failed attempts to extract eBay sold-listing data. All automated approaches (browser_exec, Puppeteer MCP, web_extract, node fetch) were blocked, with eBay returning HTTP 403 to plain fetch. The notes recommend installing Playwright/Chrome and escalating to a real browser after one 403 rather than repeating failed tools.

## Facts
- Source file: references/ebay-anti-bot-notes.md (source path /Users/davec/.hermes/skills/productivity/web-scraping/references/ebay-anti-bot-notes.md)
- Skill name: web-scraping; document dated 2026-08-23 from mini.local/pro.local market valuation session
- Four extraction methods failed: browser_exec (browser-use plugin not registered), Puppeteer MCP (Chrome binary missing), web_extract (search-only backend, Brave 429), node fetch + regex (HTTP 403 SORRY page)
- eBay sold-listing HTML requires a real browser session; plain fetch with standard UA gets 403 even with empty cookies
- Real-browser listing cards use classes s-item, s-item__title, s-item__price; these are absent from the 403 error page
- LAN Mac nodes may appear in mDNS (_ssh._tcp.local) under a Bonjour name different from DNS name (e.g., iMacM1 advertises as iMacM1, imac2.local may not resolve)
- Recommended approach: install Playwright/Chrome for sites returning HTTP 403 to plain fetch; do not retry the same failed tool three times

## Concepts
- web scraping
- eBay anti-bot detection
- HTTP 403
- Playwright browser automation
- mDNS Bonjour

## Files
- `references/ebay-anti-bot-notes.md`

_Importance: 4 · Confidence: 1_
