---
type: CommandRun
title: Craigslist gallery anchor extraction via browser_exec
description: Ran JavaScript in browser to scrape 18 Craigslist listing links
resource: agentmemory://observation/obs_mutw3cqt_ab37d66426b2
tags: ["web scraping", "browser automation", "Craigslist extractor", "gallery anchors", "commandrun"]
timestamp: 2026-10-04T14:01:43.489145+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261004_090009
importance: 5
confidence: 1
---
# Summary

A browser_exec command ran JavaScript to extract Craigslist listing anchors from a gallery page, returning 18 results. All prices parsed as empty, suggesting the price regex did not match the card text or prices are not present in the scraped elements. The output includes full Craigslist view URLs across multiple US locations.

## Facts
- Tool: browser_exec with 120s timeout
- JavaScript extracted 18 anchor elements matching href containing "/d/"
- All 18 results have empty price fields (shown as "n/a")
- URL pattern: https://www.craigslist.org/view/d/{location}-{slug}/{id}
- Locations include: winthrop harbor, chicago, waukesha, elkhart, oconomowoc, indianapolis, ypsilanti, troy, detroit, cincinnati
- Python SyntaxWarning: invalid escape sequence \d in regex string
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_8809c7fb6ce4420c82b7df339a7cd1b5

## Concepts
- web scraping
- browser automation
- Craigslist extractor
- gallery anchors

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_8809c7fb6ce4420c82b7df339a7cd1b5`

_Importance: 5 · Confidence: 1_
