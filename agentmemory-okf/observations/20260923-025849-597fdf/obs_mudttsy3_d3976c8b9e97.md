---
type: CommandRun
title: Extract hidden NodeID/NodeDesc fields from HTML
description: Parsed /tmp/ody_s200.html for hidden form state
resource: agentmemory://observation/obs_mudttsy3_d3976c8b9e97
tags: ["hidden form fields", "HTML parsing", "ASP.NET WebForms postback", "court selection", "commandrun"]
timestamp: 2026-09-23T08:13:59.881273+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A Python one-liner extracted hidden form fields from an HTML file, revealing NodeID as a comma-separated list of court IDs and NodeDesc as "All County Courts". This appears to be postback/form state (likely ASP.NET WebForms style) for a court selection interface, capturing the currently selected county courts.

## Facts
- Python script read /tmp/ody_s200.html and used regex to find input tags named NodeID and NodeDesc
- NodeID hidden field value: "100,105,110,120,130,140,150,160,180" (comma-separated numeric IDs)
- NodeDesc hidden field value: "All County Courts"
- Raw HTML also contains XML table markup immediately following the hidden inputs
- Command completed with exit_code 0

## Concepts
- hidden form fields
- HTML parsing
- ASP.NET WebForms postback
- court selection

## Files
- `/tmp/ody_s200.html`

_Importance: 4 · Confidence: 1_
