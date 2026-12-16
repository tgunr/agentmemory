---
type: WebFetch
title: Scrape eBay used RTX 3090 listings
description: Attempted to extract title, price, and URL for top 8 listings
resource: agentmemory://observation/obs_mur178fe_a5ccf694c6fe
tags: ["web scraping", "DOM manipulation", "eBay search selectors", "webfetch"]
timestamp: 2026-10-02T14:01:24.068724+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 3
confidence: 1
---
# Summary

The browser automation attempted to scrape used RTX 3090 24GB listings from eBay using a custom JavaScript snippet. The execution was successful but returned no data, suggesting the CSS selectors or the page structure did not match the script's expectations.

## Facts
- Target URL: https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000
- The scraping script returned an empty list: []
- The selector 'li.s-item' failed to find matching elements

## Concepts
- web scraping
- DOM manipulation
- eBay search selectors

_Importance: 3 · Confidence: 1_
