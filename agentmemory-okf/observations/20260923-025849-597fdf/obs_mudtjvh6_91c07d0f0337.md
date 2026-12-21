---
type: CommandRun
title: People search on FamilyTreeNow and IDCrawl blocked/empty
description: Searched for James West in Conroe, TX; FTN returned 403 Cloudflare challenge, IDC returned 202 empty
resource: agentmemory://observation/obs_mudtjvh6_91c07d0f0337
tags: ["web scraping", "Cloudflare anti-bot protection", "OSINT people search", "HTTP 403", "HTTP 202", "commandrun"]
timestamp: 2026-09-23T08:06:16.598481+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Attempted to scrape people-search results for James West in Conroe, TX from FamilyTreeNow and IDCrawl using curl with a browser user agent. FamilyTreeNow returned a 403 blocked by Cloudflare, and IDCrawl returned a 202 with an empty body, so no usable person data (age, DOB, address) was extracted.

## Facts
- FTN request returned HTTP 403 with 6020 bytes of Cloudflare challenge HTML
- IDCrawl request returned HTTP 202 with 0 bytes body
- User agent set to Chrome 126 on macOS to mimic browser
- Grep found no age/DOB/Northridge person data in either response
- Files ftn.html and idc.html saved in /tmp

## Concepts
- web scraping
- Cloudflare anti-bot protection
- OSINT people search
- HTTP 403
- HTTP 202

## Files
- `/tmp/ftn.html`
- `/tmp/idc.html`

_Importance: 5 · Confidence: 1_
