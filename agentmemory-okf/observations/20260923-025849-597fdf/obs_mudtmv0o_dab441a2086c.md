---
type: CommandRun
title: Probed district portal search links and HTTP redirect
description: Searched local ody.html and fetched odyssey.mctx.org Unsecured portal
resource: agentmemory://observation/obs_mudtmv0o_dab441a2086c
tags: ["web scraping", "ssSearchHyperlink", "LaunchSearch JavaScript", "HTTP 302 redirect", "district portal reconnaissance", "commandrun"]
timestamp: 2026-09-23T08:08:35.975012+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect search hyperlink patterns in a local HTML file and to probe the district's Odyssey portal. The local file revealed three search entry points (IDs 100, 200, 900) using LaunchSearch JavaScript. The live portal request only received a 302 redirect with minimal body content, so the saved output file was missing and follow-up greps failed.

## Facts
- Local ody.html contains three ssSearchHyperlink anchors launching Search.aspx?ID=100, ID=200, and ID=900 via javascript:LaunchSearch
- href attributes match the same LaunchSearch('Search.aspx?ID=100|200|900', false, true, sbxControlID2) pattern
- curl to https://odyssey.mctx.org/Unsecured/default.aspx with UA spoofing returned HTTP 302 with only 188 bytes downloaded
- ody_u.html was not created or is empty, so subsequent greps on it failed with "No such file or directory"
- Command exit code was 0 despite grep failures on the missing file

## Concepts
- web scraping
- ssSearchHyperlink
- LaunchSearch JavaScript
- HTTP 302 redirect
- district portal reconnaissance

## Files
- `/tmp/ody.html`
- `/tmp/ody_u.html`

_Importance: 5 · Confidence: 1_
