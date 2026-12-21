---
type: CommandRun
title: eBay search page returns error page; all listing selectors zero
description: Browser diagnostic on eBay RTX 3090 24GB search detects blocked/error state
resource: agentmemory://observation/obs_muvbj6m6_e810fdb22f74
tags: ["browser scraping", "eBay search results", "eBay error page", "DOM selector diagnostics", "anti-bot handling", "网页抓取", "commandrun"]
timestamp: 2026-10-05T14:01:42.458790+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 5
confidence: 1
---
# Summary

Diagnostic JavaScript in the browser executor confirmed the eBay search results page for "rtx 3090 24gb" (price+shipping sort, used condition filter) rendered an eBay error page ("Something went wrong on our end") rather than search results. All candidate selectors for item cards, titles, prices, and result containers returned zero, so scraping cannot proceed and retry/backoff or anti-bot handling is required.

## Facts
- Target URL: https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- document.title is "🐴 Error Page | eBay"
- Body text (194 chars): "SORRY / Something went wrong on our end / 0.f0b219b8.1791208899.c4bcc12c / Please go back and try again..."
- All listing selectors returned 0 matches: li.s-item, [data-viewport], .s-item__title, .s-item__price, a[href*="/itm/"], [role="heading"], .srp-results
- Code used env var BH_AGENT_WORKSPACE (resolved to cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a cache dir) and js() helper
- Diagnostic script exited with code 0 and timed out limit of 120s was not hit

## Concepts
- browser scraping
- eBay search results
- eBay error page
- DOM selector diagnostics
- anti-bot handling
- 网页抓取

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a`

_Importance: 5 · Confidence: 1_
