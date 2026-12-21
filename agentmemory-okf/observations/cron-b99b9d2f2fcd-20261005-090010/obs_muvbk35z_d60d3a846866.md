---
type: Observation
title: Craigslist DOM probe for RTX 3090 search
description: Browser inspection of Chicago for-sale listings after loading a sorted search
resource: agentmemory://observation/obs_muvbk35z_d60d3a846866
tags: ["browser_exec", "Craigslist DOM scraping", "JavaScript querySelectorAll", "HTML class inspection", "web scraping", "RTX 3090 listing search", "observation"]
timestamp: 2026-10-05T14:02:24.644367+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 2
confidence: 1
---
# Summary

A browser automation script loaded the Chicago Craigslist for-sale search for RTX 3090 sorted by date and inspected the page DOM. It confirmed the result count and exposed a flat li-based structure with checkbox and category controls, but the expected listing class was not present in the sampled DOM. This matters because any scraping or parsing logic must adapt to the actual Craigslist DOM instead of assuming a known listing selector.

## Facts
- browser_exec succeeded with exit_code 0 while inspecting a Chicago Craigslist for-sale search for RTX 3090 sorted by date: https://chicago.craigslist.org/search/sss?query=rtx+3090&sort=date
- The page reported “1 - 5 of 18” results and showed listings including a ZOTAC RTX 3090 Trinity 24GB in Elkhart at $1,450 posted 9/28 and an EVGA RTX 3090 FTW3 Ultra used listing, alongside many buyer “WE BUY” electronics/server posts and other computer/monitor listings.
- The DOM probe found 32 li elements: 27 with checkbox class, 1 with cat class, and 1 with no-results-hide class.
- The sampled first li was a category filter with class cat, a wanted link to the Chicago waa search for rtx 3090 sorted by date, label/count text indicating 5, and a checkbox value 20,190; the attempted li.cl-static-search-result selector did not match the sampled element.
- Browser workspace path was /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a.

## Concepts
- browser_exec
- Craigslist DOM scraping
- JavaScript querySelectorAll
- HTML class inspection
- web scraping
- RTX 3090 listing search

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a`

_Importance: 2 · Confidence: 1_
