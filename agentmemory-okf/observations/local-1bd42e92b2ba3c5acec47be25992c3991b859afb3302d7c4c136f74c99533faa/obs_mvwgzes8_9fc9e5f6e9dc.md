---
type: FileRead
title: Read GPU price monitor script
description: Inspecting gpu_price_monitor.sh for implementation details
resource: agentmemory://observation/obs_mvwgzes8_9fc9e5f6e9dc
tags: ["bash scripting", "web scraping", "error handling", "exponential backoff", "rate limiting", "fileread"]
timestamp: 2026-10-31T14:01:46.132624+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 3
confidence: 1
---
# Summary

The user is examining the source code of a shell script used for monitoring GPU prices. The script uses curl to scrape various websites and includes logic to handle rate-limiting and retries.

## Facts
- The script is a bash-based GPU price monitor targeting GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay.
- Uses a custom User-Agent string to mimic Chrome on macOS.
- Implements a retry mechanism with exponential backoff for network requests.
- Includes a specific warning about not grepping for "429" directly because it appears in price floats and eBay IDs.
- The script accepts an optional city argument, defaulting to "chicago".

## Concepts
- bash scripting
- web scraping
- error handling
- exponential backoff
- rate limiting

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
