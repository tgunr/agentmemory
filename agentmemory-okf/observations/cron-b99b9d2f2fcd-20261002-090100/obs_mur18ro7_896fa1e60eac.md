---
type: CommandRun
title: eBay RTX 3090 scraper retry returned error page, zero results
description: Second attempt to scrape used RTX 3090 24GB listings on eBay failed with an error page
resource: agentmemory://observation/obs_mur18ro7_896fa1e60eac
tags: ["web scraping", "browser automation", "eBay search URL parameters", "DOM querying via JS injection", "scraper blocking / rate limiting", "cron job execution", "price monitoring", "commandrun"]
timestamp: 2026-10-02T14:02:35.668909+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 4
confidence: 1
---
# Summary

The browser agent retried scraping eBay search results for used RTX 3090 24GB GPUs, but the page loaded as eBay's error page instead of search results, yielding an empty result set. This indicates eBay is likely rate-limiting or blocking the automated browser, so the scraping strategy (selectors, waiting, or access method) needs revision rather than another identical retry.

## Facts
- Navigated to https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000 (sorted by price+shipping lowest, condition filter used)
- Waited for load plus a 5 second sleep before extracting data
- document.title returned "🐴 Error Page | eBay"
- DOM query for li.s-item returned an empty array []
- Extraction script pulled .s-item__title, .s-item__price, and a.s-item__link href (query string stripped), truncated titles to 70 chars, limited to first 8 items
- Run succeeded at the browser-tool level (exit_code 0) but produced no listing data
- Environment: Hermes profile "ollama" browser-use workspace, executed as a cron job (cron_b99b9d2f2fcd)

## Concepts
- web scraping
- browser automation
- eBay search URL parameters
- DOM querying via JS injection
- scraper blocking / rate limiting
- cron job execution
- price monitoring

_Importance: 4 · Confidence: 1_
