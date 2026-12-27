---
type: CommandRun
title: Extracted search links from ODY portal HTML
description: Regex scan of cached portal page found three search endpoints
resource: agentmemory://observation/obs_mudtv6xf_2d559e66abf0
tags: ["web scraping", "regex extraction", "county court portal", "commandrun"]
timestamp: 2026-09-23T08:15:04.655698+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python regex scan of the cached ODY portal HTML extracted three ssSearchHyperlink entries and their corresponding search IDs. These IDs identify Criminal Records, Civil & Probate Case Records, and Court Calendar search pages.

## Facts
- Command read /tmp/ody_def2.html and searched for LaunchSearch URLs and ssSearchHyperlink anchors.
- Found Criminal Records -> Search.aspx?ID=100.
- Found Civil & Probate Case Records -> Search.aspx?ID=200.
- Found Court Calendar -> Search.aspx?ID=900.
- Command exited successfully with code 0.

## Concepts
- web scraping
- regex extraction
- county court portal

## Files
- `/tmp/ody_def2.html`

_Importance: 4 · Confidence: 1_
