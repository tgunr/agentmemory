---
type: FileRead
title: Read gpu_cl_parse.py: Craigslist static listing parser
description: Python helper for gpu_price_monitor.sh that scrapes Craigslist no-JS listings with regexes
resource: agentmemory://observation/obs_mvzdzaev_c278ebc4b42f
tags: ["Craigslist scraping", "regex HTML parsing", "GPU price monitoring", "static no-JS fallback page", "noise ad filtering", "shell/python separation", "fileread"]
timestamp: 2026-11-02T15:01:00.146007+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 3
confidence: 1
---
# Summary

Read the Craigslist GPU price parser script that supports gpu_price_monitor.sh. It uses regexes against Craigslist's static no-JS results shell to extract title, price, location, and URL, filtering dealer/wanted ads, and runs as a stdin-to-stdout filter when executed directly. Important as the parsing stage of the GPU price monitoring pipeline.

## Facts
- File: /Users/davec/.hermes/profiles/ollama/scripts/gpu_cl_parse.py (64 lines, 2020 bytes, not truncated)
- Purpose: helpers for gpu_price_monitor.sh; Craigslist serves a no-JS static shell (ol.cl-static-search-results) so listings are parseable with curl; kept in a separate file to avoid shell/python quote-escaping bugs
- Imports: re, sys, html as H
- Regexes: LI_RE matches <li class="cl-static-search-result">...</li>; A_RE href; TITLE_RE div.title; PRICE_RE div.price with optional $ and comma digits; LOC_RE div.location; all re.S
- NOISE_RE (re.I) filters non-product ads: "we buy/pay", "wanted:", "looking for", "buyer", "we're buying", "cash for", "sell your", "for sale by dealer"
- clean(s): strips HTML tags, html.unescapes, collapses whitespace, trims
- parse(data, limit=6, filter_noise=True): iterates LI_RE matches, requires link + title, filters noise titles, price formatted as "$" + digits or "n/a", returns dicts with title, price, location, url; stops at limit
- CLI __main__: reads stdin, calls parse(raw), prints "(no parseable listings)" if empty, else lines "- title[:70] | price[ — location] | url"

## Concepts
- Craigslist scraping
- regex HTML parsing
- GPU price monitoring
- static no-JS fallback page
- noise ad filtering
- shell/python separation

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_cl_parse.py`

_Importance: 3 · Confidence: 1_
