---
type: Error
title: Browser fetch to Craigslist failed
description: Attempt to load Craigslist Chicago RTX 3090 search via browser JavaScript failed with TypeError: Failed to fetch
resource: agentmemory://observation/obs_mvwh14hb_9b9dcb6a7e36
tags: ["browser automation", "JavaScript fetch", "browser_harness", "Craigslist search", "error"]
timestamp: 2026-10-31T14:03:06.091154+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 2
confidence: 1
---
# Summary

An automated browser attempt to query Craigslist for an RTX 3090 failed before returning any page content. The browser JavaScript fetch was rejected with a TypeError, so the search could not be completed through that direct fetch method.

## Facts
- browser_exec attempted to fetch https://chicago.craigslist.org/search/sss?query=rtx+3090&sort=date and read the first 200 characters.
- The tool returned success: false with exit_code 1 and empty stdout.
- JavaScript evaluation raised RuntimeError: JavaScript evaluation failed at line 1, column 1: TypeError: Failed to fetch.
- The failure occurred inside browser_harness/helpers.py while evaluating JavaScript with await_promise.

## Concepts
- browser automation
- JavaScript fetch
- browser_harness
- Craigslist search

## Files
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/lib/python3.14/site-packages/browser_harness/helpers.py`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/a4244baecfb147fd985df7525acc4d79/venv/lib/python3.14/site-packages/browser_harness/run.py`

_Importance: 2 · Confidence: 1_
