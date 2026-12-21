---
type: Observation
title: Craigslist scrape captured URLs but titles and prices were missing
description: Browser automation queried Chicago Craigslist for RTX 3090, RTX 4080, Tesla P40, and RTX A4000 listings
resource: agentmemory://observation/obs_mur19ln9_f1ba2b731538
tags: ["browser_exec automation", "Craigslist scraping", "CSS selector mismatch", "DOM inspection", "used GPU market research", "observation"]
timestamp: 2026-10-02T14:03:14.514173+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 4
confidence: 1
---
# Summary

A browser automation script searched Chicago Craigslist for four GPU/server queries and tried to parse titles and prices from search result cards. The selectors did not match the current page DOM, so titles and prices were unavailable, although listing URLs were partly captured. This means the extraction logic needs updated selectors or a different parsing approach before the data is usable.

## Facts
- The script looped over queries rtx+3090, rtx+4080, tesla+p40, and rtx+a4000 on chicago.craigslist.org/search/sss with sort=date and a 3-second wait per page.
- Extraction used .title and .price selectors plus the first anchor containing /d/; every returned item had title "?" and price "n/a".
- URLs were still captured for many results, including a Razer Blade 16 NVIDIA RTX 4080 listing, a Niles GeForce RTX 4080 listing, and several "we buy computer servers" listings.
- Raw HTML for the first result showed class "cl-search-result cl-search-view-mode-gallery" with an inner "gallery-card" and a "main" anchor, and data-pid="7974648954"; no .title or .price elements appeared in the sampled markup.
- Some results had no URL and returned "n/a", indicating empty or unmatched listing elements.

## Concepts
- browser_exec automation
- Craigslist scraping
- CSS selector mismatch
- DOM inspection
- used GPU market research

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_37c1d3cf7b9c469f8444920f5f2d6500`

_Importance: 4 · Confidence: 1_
