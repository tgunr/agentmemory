---
type: discovery
title: Craigslist search result DOM selectors identified
description: browser_exec ran JS to probe Craigslist listing element structure
resource: agentmemory://observation/obs_muvbk6ia_2c072f1a9151
tags: ["web scraping", "DOM selectors", "Craigslist", "discovery"]
timestamp: 2026-10-05T14:02:28.974529+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261005_090010
importance: 4
confidence: 1
---
# Summary

Ran JavaScript in the browser to probe Craigslist search result selectors. Confirmed .cl-search-result and [data-pid] as the primary listing containers (21 and 18 matches), with gallery-card structure for images and title/meta anchors below. This informs how a Craigslist scraper should locate and parse individual postings.

## Facts
- Selector counts: .cl-search-result=21, [data-pid]=18, .title=4, .priceinfo=8, .location=0, .search-results=0, main=1, [role="listitem"]=0
- Listing root element: div with data-pid attribute and class "cl-search-result cl-search-view-mode-gallery"
- Gallery structure: .cl-search-result > .gallery-card > .cl-gallery > .gallery-inner > a.main.singleton > img
- Title anchor classes: cl-app-anchor cl-search-anchor text-only posting-title; meta info in .meta-line with .result-posted-date
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a

## Concepts
- web scraping
- DOM selectors
- Craigslist

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_51ceb40a4ec94caba9437e4b36b2444a`

_Importance: 4 · Confidence: 1_
