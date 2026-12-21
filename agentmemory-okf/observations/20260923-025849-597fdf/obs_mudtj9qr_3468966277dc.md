---
type: CommandRun
title: Fetched vitalrecordsindex.com Montgomery County Texas marriage records page
description: curl downloaded /tmp/vri.html and extracted unique href links
resource: agentmemory://observation/obs_mudtj9qr_3468966277dc
tags: ["web scraping", "curl", "HTML href extraction", "vital records", "Texas marriage records", "actas de matrimonio Texas", "commandrun"]
timestamp: 2026-09-23T08:05:48.431309+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

A terminal command used curl with a browser user-agent to fetch the Montgomery County Texas marriage records page from vitalrecordsindex.com, saving the HTML to /tmp/vri.html. It then extracted unique href attributes, revealing a directory of Texas county marriage record pages and several article links, likely for reconnaissance or data collection purposes.

## Facts
- URL: https://www.vitalrecordsindex.com/texas-marriage-records/d/county/Montgomery
- HTTP 200, download size 179107 bytes
- Saved to /tmp/vri.html
- Unique hrefs include county pages: Angelina, Bell, Bexar, Bowie, Brazoria, Brazos, Cameron, Collin, Comal, Cooke, Dallas
- Unique hrefs also include article pages under /texas-marriage-records/article/ and base pages /about, /privacy, /terms
- Second grep for 'west' produced no matching output

## Concepts
- web scraping
- curl
- HTML href extraction
- vital records
- Texas marriage records
- actas de matrimonio Texas

## Files
- `/tmp/vri.html`

_Importance: 3 · Confidence: 1_
