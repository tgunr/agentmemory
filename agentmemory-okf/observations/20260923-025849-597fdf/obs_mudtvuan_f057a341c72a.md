---
type: CommandRun
title: Extract NodeID/NodeDesc hidden inputs from court HTML
description: Parsed /tmp/ody_s900.html for Node-prefixed form fields
resource: agentmemory://observation/obs_mudtvuan_f057a341c72a
tags: ["HTML form parsing", "hidden input extraction", "court portal scraping", "commandrun"]
timestamp: 2026-09-23T08:15:34.938533+00:00
source: agentmemory
session_id: 20260923_025849_597fdf
importance: 4
confidence: 1
---
# Summary

A regex scan of the saved court portal HTML surfaced two Node-prefixed hidden inputs: a comma-separated list of NodeIDs and a single NodeDesc value of "All County Courts". This reveals how the portal encodes selectable court nodes for downstream requests.

## Facts
- Source file: /tmp/ody_s900.html
- NodeID = 100,105,110,120,130,140,150,160,180
- NodeDesc = All County Courts

## Concepts
- HTML form parsing
- hidden input extraction
- court portal scraping

## Files
- `/tmp/ody_s900.html`

_Importance: 4 · Confidence: 1_
