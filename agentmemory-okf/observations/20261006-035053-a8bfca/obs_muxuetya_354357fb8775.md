---
type: CommandRun
title: grep for loadTaxonomyFromServer in main.js
description: Searched taxonomy loading logic in imgtagplus static JS
resource: agentmemory://observation/obs_muxuetya_354357fb8775
tags: ["taxonomy fetching", "API integration", "JavaScript async/await", "commandrun"]
timestamp: 2026-10-07T08:25:44.480744+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

A grep command located the loadTaxonomyFromServer function and its call site in main.js. The function fetches taxonomy axes from the server API, transforms them into a local structure, and is invoked during module initialization to populate taxonomy UI chips.

## Facts
- Function loadTaxonomyFromServer defined at line 1329 in /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js
- Function fetches taxonomy from /api/taxonomy via fetch and readJson
- Parses data.taxonomy.axes into taxonomyAxes array and populates axisDefByKey Map
- Function is called at line 1454 after buildTaxonomyChips() and buildBatchTaxChips()

## Concepts
- taxonomy fetching
- API integration
- JavaScript async/await

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/static/main.js`

_Importance: 5 · Confidence: 1_
