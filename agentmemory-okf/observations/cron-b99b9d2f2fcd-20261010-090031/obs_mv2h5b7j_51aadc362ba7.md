---
type: Error
title: Browser script failed due to NameError
description: Attempted to scrape Craigslist for RTX 3090 listings
resource: agentmemory://observation/obs_mv2h5b7j_51aadc362ba7
tags: ["web scraping", "Python NameError", "urllib.parse.quote_plus", "DOM manipulation", "error"]
timestamp: 2026-10-10T14:13:16.154920+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261010_090031
importance: 4
confidence: 1
---
# Summary

An attempt to automate web scraping on Craigslist failed because the Python script used an undefined function 'quote_plus'. This prevented the construction of the search URL and subsequent data extraction.

## Facts
- The script failed because 'quote_plus' was used without being imported from urllib.parse
- The intended goal was to scrape Craigslist Chicago for GPU listings (RTX 3090, Tesla, P40)
- The error occurred during execution of the browser_exec tool

## Concepts
- web scraping
- Python NameError
- urllib.parse.quote_plus
- DOM manipulation

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_9259f3bc7c864490896dd70735b7f6ad`

_Importance: 4 · Confidence: 1_
