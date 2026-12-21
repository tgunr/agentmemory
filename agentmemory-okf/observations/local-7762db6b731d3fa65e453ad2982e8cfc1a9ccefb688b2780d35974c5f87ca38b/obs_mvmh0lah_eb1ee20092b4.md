---
type: Observation
title: eBay RTX 3090 search returned no parsed listings
description: Browser automation query using DOM selectors produced an empty result.
resource: agentmemory://observation/obs_mvmh0lah_eb1ee20092b4
tags: ["browser automation", "web scraping", "eBay search results", "DOM selectors", "product listing extraction", "observation"]
timestamp: 2026-10-24T14:04:59.462393+00:00
source: agentmemory
session_id: local-7762db6b731d3fa65e453ad2982e8cfc1a9ccefb688b2780d35974c5f87ca38b
importance: 2
confidence: 1
---
# Summary

A browser automation script searched eBay for an RTX 3090 24GB and attempted to extract listing data via DOM selectors. The extraction returned no products, suggesting the page structure or loaded content did not match the assumed selectors. This is relevant for debugging future eBay scraping attempts.

## Facts
- browser_exec opened a new tab to an eBay search for "rtx 3090 24gb" with _sop=15 and LH_ItemCondition=3000.
- wait_for_load() completed before injecting JavaScript to collect eBay listing cards.
- The script queried selectors including .s-card, .s-item__wrapper, and li.s-item, extracting title, price, and link from child elements.
- Entries with a title containing "Shop on" were filtered out, and the script returned the first 8 matches.
- The parsed result was an empty JSON array ([]), indicating no matching product cards were found with those selectors.
- Execution returned success true with exit_code 0 in workspace /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_5d0b0d2016174f69b133ea5bb6471943.

## Concepts
- browser automation
- web scraping
- eBay search results
- DOM selectors
- product listing extraction

_Importance: 2 · Confidence: 1_
