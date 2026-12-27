---
type: CommandRun
title: Sheriff site inmate report endpoints discovered
description: Terminal curl and grep reconnaissance of VINE and Potter County Sheriff
resource: agentmemory://observation/obs_mudwazok_8cfa06ad14a5
tags: ["web scraping", "HTTP reconnaissance", "inmate roster discovery", "PDF report endpoints", "commandrun"]
timestamp: 2026-09-23T09:23:20.995014+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

The command fetched VINE Link and the Potter County Sheriff homepage using curl with a Chrome user agent, then searched the sheriff HTML for roster/inmate/prisoner/report links. Both sites returned HTTP 200. The sheriff site exposed PDF report endpoints for arrest summaries and prisoner offenses, indicating potential public inmate lookup data sources.

## Facts
- VINE Link returned HTTP 200 with 61743 bytes saved to /tmp/vine2.html
- Potter County Sheriff homepage returned HTTP 200 with 616461 bytes saved to /tmp/psheriff.html
- Grep found ArrestSummaryReport.pdf and PrisonerAndTheirOffensesReport.pdf links on public.pottercountysheriff.org/pottersheriff/
- Three unique report hrefs matched roster/inmate/prisoner/report patterns

## Concepts
- web scraping
- HTTP reconnaissance
- inmate roster discovery
- PDF report endpoints

## Files
- `/tmp/vine2.html`
- `/tmp/psheriff.html`

_Importance: 4 · Confidence: 1_
