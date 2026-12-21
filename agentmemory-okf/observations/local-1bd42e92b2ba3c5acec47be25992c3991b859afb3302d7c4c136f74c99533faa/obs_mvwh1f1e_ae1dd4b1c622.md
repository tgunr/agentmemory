---
type: Search
title: Craigslist Chicago RTX 3090 search results
description: Browser script scraped static Craigslist results for used RTX 3090 listings in Chicago, sorted by date
resource: agentmemory://observation/obs_mvwh1f1e_ae1dd4b1c622
tags: ["Craigslist scraping", "browser automation", "JavaScript DOM querySelectorAll", "used GPU pricing", "RTX 3090", "search"]
timestamp: 2026-10-31T14:03:19.774581+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 2
confidence: 1
---
# Summary

A browser-exec JavaScript snippet was run against Chicago Craigslist to search for RTX 3090 listings by date, scraping static result elements. It returned five items including two usable GPU listings ($1,500 EVGA FTW3 ULTRA and $650 Ventus 3x), plus a full bundle sale and a non-GPU buyer post, which may need filtering when monitoring prices.

## Facts
- Search URL: https://chicago.craigslist.org/search/sss?query=rtx+3090&sort=date
- Script queried '.cl-static-search-result li', '.result-info', and '.cl-search-result' elements, collecting up to 5 items with text and first link href
- Result 1: "Selling my MOBO, RAM, CPU, PSU, & GPU" in Logan Square, $2,500 (full component bundle, not a GPU-only sale)
- Result 2: EVGA RTX 3090 FTW3 ULTRA - USED, Logan Square, $1,500, posted 10/28
- Result 3: Nvidia GeForce RTX 3090 Ventus 3x 24g OC, south chicagoland (Downers Grove), $650, posted 10/19
- Result 4: Nivida MSI RTX 3090, south chicagoland (Downers Grove), $550, posted 10/14
- Result 5: "WE PAY TOP DOLLAR FOR ELECTRONICS..." buyer in Winthrop Harbor, not an RTX 3090 listing
- Listing links use craigslist.org/view/d/... URL format, e.g. .../1MmNqN3AkCjfzkPUrKrmkc for the $1,500 EVGA
- Browser workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d

## Concepts
- Craigslist scraping
- browser automation
- JavaScript DOM querySelectorAll
- used GPU pricing
- RTX 3090

_Importance: 2 · Confidence: 1_
