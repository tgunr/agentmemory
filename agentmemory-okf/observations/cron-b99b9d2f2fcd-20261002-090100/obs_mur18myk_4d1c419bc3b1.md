---
type: Observation
title: Craigslist RTX 3090 extraction returned incomplete price and URL data
description: Browser automation queried Craigslist result elements for titles, prices, and links.
resource: agentmemory://observation/obs_mur18myk_4d1c419bc3b1
tags: ["Craigslist scraping", "browser automation", "DOM selectors", "RTX 3090", "price and URL extraction", "observation"]
timestamp: 2026-10-02T14:02:29.562108+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 3
confidence: 1
---
# Summary

The agent used browser automation to scrape Craigslist for RTX 3090 listings. Extraction succeeded at the DOM level but did not capture usable prices or links, and many results were unrelated buyer posts.

## Facts
- A browser_exec JavaScript snippet targeted div.cl-search-result, li.cl-search-result, and a.posting-title elements.
- The script returned 8 records with title, price, and URL fields.
- Most results were buyer/wanted ads or generic computer server and electronics listings, not RTX 3090 sale listings.
- One actual GPU listing was identified: ZOTAC RTX 3090 Trinity 24GB - Excellent Condition.
- All price and URL fields were n/a, indicating a selector or page-structure mismatch prevented price and href extraction.

## Concepts
- Craigslist scraping
- browser automation
- DOM selectors
- RTX 3090
- price and URL extraction

_Importance: 3 · Confidence: 1_
