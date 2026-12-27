---
type: CommandRun
title: Fetched court calendar page (ID=900) and extracted NodeID/NodeDesc
description: odyssey.mctx.org County/Search.aspx scrape
resource: agentmemory://observation/obs_mudtvb0n_6af9498345ab
tags: ["web scraping", "Odyssey court system", "hidden form fields", "court calendar", "commandrun"]
timestamp: 2026-09-23T08:15:09.955722+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

Fetched the Montgomery County Odyssey court calendar search page (ID=900) to determine which court nodes it covers. The page posts a single combined NodeID list (100,105,110,120,130,140,150,160,180) labeled "All County Courts", confirming district courts are not a separate selectable node on this site.

## Facts
- URL https://odyssey.mctx.org/County/Search.aspx?ID=900 returned HTTP 200, 160168 bytes
- NodeID hidden field value = "100,105,110,120,130,140,150,160,180"
- NodeDesc hidden field value = "All County Courts"
- ID=900 represents the court calendar; DISTRICT data is not a separate node on this site

## Concepts
- web scraping
- Odyssey court system
- hidden form fields
- court calendar

## Files
- `/tmp/ody_s900.html`

_Importance: 4 · Confidence: 1_
