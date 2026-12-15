---
type: FileRead
title: Read Craigslist parser script
description: Inspecting gpu_cl_parse.py for scraping logic
resource: agentmemory://observation/obs_mvxyj0ua_2b3461f95306
tags: ["regex parsing", "web scraping", "HTML parsing", "data cleaning", "fileread"]
timestamp: 2026-11-01T15:00:40.829758+00:00
source: agentmemory
session_id: local-379e381695ac0dc58260608102870017d7de64e2d04b195e560fa6314f6d745a
importance: 3
confidence: 1
---
# Summary

The user inspected a Python helper script designed to parse static HTML from Craigslist. This script is used by a shell script (gpu_price_monitor.sh) to monitor GPU prices by filtering out noise and extracting structured data.

## Facts
- The script parses Craigslist static HTML via regex to extract GPU listings.
- Regex patterns target <li class="cl-static-search-result"> tags for title, price, location, and URL.
- Includes a NOISE_RE filter to skip non-product ads like "we buy" or "wanted".
- Uses sys.stdin.read() to process raw HTML data from a shell pipe.

## Concepts
- regex parsing
- web scraping
- HTML parsing
- data cleaning

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_cl_parse.py`

_Importance: 3 · Confidence: 1_
