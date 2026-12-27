---
type: CommandRun
title: Fetched abacus.ai help search index and sitemap files
description: curl requests to three abacus.ai/help endpoints all returned HTTP 200
resource: agentmemory://observation/obs_mti7ru8e_0713ef26f1c7
tags: ["web scraping", "sitemap.xml", "search index", "cURL HTTP fetch", "commandrun"]
timestamp: 2026-09-01T05:15:45.182611+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

Ran a bash loop with curl to fetch three abacus.ai help index/sitemap endpoints. All three returned HTTP 200 with sizes ranging from 24KB to 6.3MB. The sitemap.xml was partially printed and shows help page URLs such as https://abacus.ai/help/api.

## Facts
- https://abacus.ai/help/search-index.json returned 200, 6278224 bytes
- https://abacus.ai/help/search/algolia.json returned 200, 23999 bytes
- https://abacus.ai/help/sitemap.xml returned 200, 32025 bytes
- Sitemap begins with urlset containing url https://abacus.ai/help/api with changefreq weekly
- Output was saved to /tmp/abx; command exit code 0

## Concepts
- web scraping
- sitemap.xml
- search index
- cURL HTTP fetch

## Files
- `/tmp/abx`

_Importance: 3 · Confidence: 1_
