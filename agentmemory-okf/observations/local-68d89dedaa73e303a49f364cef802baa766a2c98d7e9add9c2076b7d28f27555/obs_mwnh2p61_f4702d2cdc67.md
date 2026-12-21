---
type: discovery
title: SVG text extraction from card-back-88.9x50.8.svg groups
description: Python ElementTree script rebuilds text from per-glyph x positions in "capacity" and "label" groups
resource: agentmemory://observation/obs_mwnh2p61_f4702d2cdc67
tags: ["SVG text extraction", "ElementTree XML parsing", "per-glyph text positioning", "letter-spacing reconstruction", "discovery"]
timestamp: 2026-11-19T11:34:06.309663+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 4
confidence: 1
---
# Summary

Inspected the card back SVG artwork to recover its text content by sorting per-glyph <text> elements on their x coordinates. The four capability labels and the capacity strip were successfully identified, though the heuristic gap thresholds (1.6/1.3) falsely insert spaces between letters, so a larger threshold or use of letter-spacing/tspan data is needed for exact strings.

## Facts
- Script parsed card-back-88.9x50.8.svg in /Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back using xml.etree.ElementTree with SVG namespace http://www.w3.org/2000/svg
- Text inside SVG groups is stored as one <text> element per character, each with an x coordinate, so reading order must be rebuilt by sorting on x
- Group id "label" contains four labels: "CNC WOODWORKING", "LASER CUTTING", "EPOXY INLAY", "MODEL TOP ART" (extraction shows spaces between every letter due to 1.3 gap threshold being too small)
- Group id "capacity" rebuilds to approximately "SHEET TO 36 × 18 IN · ONE-OFFS TO SHORT RUNS" (output: "SH EET TO 36 × 18 IN · O N E-O FFS TO SH O R T R U N S")
- Space-insertion threshold on x gaps was 1.6 for capacity and 1.3 for label; both are too low, inserting spaces between letters within words
- Exit code 0; heredoc script auto-approved by previously saved "always" approval

## Concepts
- SVG text extraction
- ElementTree XML parsing
- per-glyph text positioning
- letter-spacing reconstruction

## Files
- `/Users/davec/Library/CloudStorage/Nextcloud-cloud.polymicro.net-Dave/CTC/Marketing/card-back/card-back-88.9x50.8.svg`

_Importance: 4 · Confidence: 1_
