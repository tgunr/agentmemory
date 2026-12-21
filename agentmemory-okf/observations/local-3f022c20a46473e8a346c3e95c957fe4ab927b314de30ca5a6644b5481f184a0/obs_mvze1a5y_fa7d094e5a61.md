---
type: CommandRun
title: Craigslist scraping script failed due to missing browser_helpers module
description: Python regex-based scraper attempted via browser_exec but could not import required helper module
resource: agentmemory://observation/obs_mvze1a5y_fa7d094e5a61
tags: ["web scraping", "regex HTML parsing", "Craigslist", "browser automation", "Python", "commandrun"]
timestamp: 2026-11-02T15:02:33.139055+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 3
confidence: 1
---
# Summary

A browser_exec command ran a Python script designed to scrape Craigslist GPU listings using regex-based HTML parsing without bs4. The script failed immediately at import time because the browser_helpers module (providing goto_url, wait_for_load, page_info, js) was not available in the execution environment. No actual scraping or network requests occurred.

## Facts
- Python script attempted to scrape chicago.craigslist.org for GPU listings (rtx 3090, rtx 4080, tesla p40, rtx a4000)
- Script used regex HTML parsing instead of BeautifulSoup (bs4)
- Execution failed with ModuleNotFoundError: No module named 'browser_helpers'
- Exit code was 0 but stderr showed the traceback; no data was scraped
- Workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae

## Concepts
- web scraping
- regex HTML parsing
- Craigslist
- browser automation
- Python

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 3 · Confidence: 1_
