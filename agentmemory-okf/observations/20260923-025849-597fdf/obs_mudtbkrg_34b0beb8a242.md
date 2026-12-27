---
type: CommandRun
title: Fetched and parsed Jessica Myrick-West Babylist registry
description: curl downloaded registry page; Python stripped HTML tags
resource: agentmemory://observation/obs_mudtbkrg_34b0beb8a242
tags: ["web scraping", "curl", "HTML parsing", "Babylist", "commandrun"]
timestamp: 2026-09-23T07:59:49.464767+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A terminal command downloaded the Babylist baby registry page for Jessica Myrick-West and James West Jr., saving 212,545 bytes to /tmp/babylist.html with an HTTP 200 response. A Python snippet then stripped scripts, styles, tags, and whitespace to expose the registry text, confirming the couple, Conroe TX location, and October 12, 2026 due date.

## Facts
- curl fetched https://my.babylist.com/baby-jessica-myrick-west with a Chrome user agent and saved HTML to /tmp/babylist.html
- Server returned HTTP 200 with 212,545 bytes of content
- Python removed script/style tags, unescaped HTML entities, stripped tags, and collapsed whitespace
- Registry page identifies Jessica Myrick-West & James West Jr. of Conroe, TX, due October 12, 2026

## Concepts
- web scraping
- curl
- HTML parsing
- Babylist

## Files
- `/tmp/babylist.html`

_Importance: 3 · Confidence: 1_
