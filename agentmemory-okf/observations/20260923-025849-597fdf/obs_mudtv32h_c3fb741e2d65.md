---
type: CommandRun
title: Inspect Odyssey search entry point in saved HTML
description: Extracted snippet around Search.aspx?ID=200 from /tmp/ody_def2.html
resource: agentmemory://observation/obs_mudtv32h_c3fb741e2d65
tags: ["Odyssey Public Access", "case records search", "HTML scraping", "commandrun"]
timestamp: 2026-09-23T08:14:59.652779+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 3
confidence: 1
---
# Summary

The terminal command located the relevant Odyssey Public Access search navigation markup in the saved HTML. It confirms the page exposes Criminal Records and Civil & Probate Case Records search links and a single all-county-courts location selector.

## Facts
- File inspected: /tmp/ody_def2.html
- Found link LaunchSearch('Search.aspx?ID=100', false, true, sbxControlID2) labeled Criminal Records
- Found link LaunchSearch('Search.aspx?ID=200', false, true, sbxControlID2) labeled Civil & Probate Case Records
- Location selector sbxControlID2 has one option: All County Courts with values 100,105,110,120,130,140,150,160,180

## Concepts
- Odyssey Public Access
- case records search
- HTML scraping

## Files
- `/tmp/ody_def2.html`

_Importance: 3 · Confidence: 1_
