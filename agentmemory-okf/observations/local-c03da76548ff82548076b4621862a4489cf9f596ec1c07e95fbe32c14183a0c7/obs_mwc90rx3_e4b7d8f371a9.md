---
type: Observation
title: eBay GPU search batch 1 failed to parse listings
description: Browser automation ran four eBay used-GPU queries in session gpu-ebay but returned no usable listing data.
resource: agentmemory://observation/obs_mwc90rx3_e4b7d8f371a9
tags: ["eBay search scraping", "browser automation", "JavaScript DOM parsing", "regex escape warning", "Python SyntaxWarning", "observation"]
timestamp: 2026-11-11T15:03:11.701196+00:00
source: agentmemory
session_id: local-c03da76548ff82548076b4621862a4489cf9f596ec1c07e95fbe32c14183a0c7
importance: 3
confidence: 1
---
# Summary

The agent ran a browser-based scrape of four used GPU searches on eBay, expecting up to eight listings per query. The script loaded the pages and attempted DOM extraction, but every query produced no parseable items, so no pricing or listing data was recovered. The regex warning points to a fragile parsing setup, though the immediate failure is that the selectors or page content yielded no usable items.

## Facts
- Session gpu-ebay; browser_exec returned success true with exit_code 0 and JSON output.
- Queries were "rtx 3090 24gb", "rtx 4080 super", "tesla p40 24gb", and "rtx a4000".
- The script opened the first eBay search with new_tab and used goto_url for later queries, with wait_for_load and a 3-second sleep before extraction.
- Search URLs used eBay parameters _nkw for the query, _sop=15, and LH_ItemCondition=3000 for used items.
- JavaScript parsed .s-item elements using .s-item__title, .s-item__price, and .s-item__link, skipping incomplete items and "Shop on eBay", truncating titles to 90 chars, and returning up to 8 items per query.
- All four queries returned FAILED/no parse with empty item arrays, so no eBay prices, titles, or links were collected.
- stderr contained a SyntaxWarning: "\s" is an invalid escape sequence, with a suggestion to use a raw string or double backslash.
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_b582ce2644a04cf598e01f09088b14ef

## Concepts
- eBay search scraping
- browser automation
- JavaScript DOM parsing
- regex escape warning
- Python SyntaxWarning

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_b582ce2644a04cf598e01f09088b14ef`

_Importance: 3 · Confidence: 1_
