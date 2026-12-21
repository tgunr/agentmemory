---
type: CommandRun
title: eBay RTX 3090 24GB used listing scrape returned 0 items
description: browser_exec script scraped eBay search page and saved empty result to ebay_3090.json
resource: agentmemory://observation/obs_muvbj4at_45fd1e332666
tags: ["web scraping", "browser automation", "eBay search", "CSS selectors", "empty result debugging", "RTX 3090 price tracking", "commandrun"]
timestamp: 2026-10-05T14:01:39.456658+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 5
confidence: 1
---
# Summary

A cron-triggered browser automation script navigated to the eBay search results for used RTX 3090 24GB cards sorted by lowest price and attempted to extract titles, prices, and links via DOM selectors. It completed successfully but found zero matching items, meaning the selectors no longer match eBay's current markup, the page was blocked/captcha'd, or results did not render before the JS ran. The empty dataset was still written to ebay_3090.json, so downstream price-tracking steps will see no data until selectors, waits, or anti-bot handling are fixed.

## Facts
- Opened eBay search URL: https://www.ebay.com/sch/i.html?_nkw=rtx+3090+24gb&_sop=15&LH_ItemCondition=3000 (sorted by price+shipping lowest, condition=used)
- Script used wait_for_load() then js() to iterate document.querySelectorAll('li.s-item, li[data-viewport]')
- Extracted selectors: .s-item__title / .s-item__title span / [role="heading"] span for title; .s-item__price / [itemprop="price"] for price; a.s-item__link / a[href*="/itm/"] for link (query string stripped)
- Result was {"count":0,"items":[]} — no listings matched
- Output written to $BH_AGENT_WORKSPACE/ebay_3090.json with the JSON string; stdout printed first 3000 chars
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a
- Timeout set to 180s; exit_code 0 and success true (HTTP/parse path ran without error)

## Concepts
- web scraping
- browser automation
- eBay search
- CSS selectors
- empty result debugging
- RTX 3090 price tracking

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a/ebay_3090.json`

_Importance: 5 · Confidence: 1_
