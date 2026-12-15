---
type: FileRead
title: Read gpu_cl_parse.py
description: Examining Craigslist static listing parser
resource: agentmemory://observation/obs_mxnlr0e0_9538f623d52d
tags: ["regex parsing", "web scraping", "static HTML parsing", "Craigslist scraper", "fileread"]
timestamp: 2026-12-14T18:24:41.400608+00:00
source: agentmemory
session_id: local-65f89c482243e6c7c46bad709163a2cde24535ed44c383aa4a23243a879b165c
importance: 3
confidence: 1
---
# Summary

The user read the content of `gpu_cl_parse.py` to understand how the Craigslist scraper works. This script is designed to parse static HTML to avoid JavaScript rendering requirements.

## Facts
- The script is a Python helper for `gpu_price_monitor.sh`
- It uses regex to parse Craigslist's no-JS static shell (`ol.cl-static-search-results`)
- It extracts title, price, location, and URL from HTML list items
- It includes a `NOISE_RE` filter to skip ads (e.g., "we buy", "wanted")
- The script reads from `sys.stdin` and prints formatted results

## Concepts
- regex parsing
- web scraping
- static HTML parsing
- Craigslist scraper

## Files
- `/Users/davec/.hermes/_retired/ollama-20261214_003800/scripts/gpu_cl_parse.py`

_Importance: 3 · Confidence: 1_
