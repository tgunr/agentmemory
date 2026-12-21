---
type: CommandRun
title: Fetched and extracted MultiBuild printing guidelines docs
description: curl download of two docs pages followed by python HTML-to-text extraction
resource: agentmemory://observation/obs_mv2mjl6j_3081c36e30d1
tags: ["3D printing settings", "stack printing", "ironing", "multi-material printing", "PLA/PETG", "material shrinkage", "HTML text extraction", "curl documentation fetch", "commandrun"]
timestamp: 2026-10-10T16:44:20.344249+00:00
source: agentmemory
session_id: 20261010_113107_103528
importance: 3
confidence: 1
---
# Summary

The agent verified MultiBuild documentation content by fetching the printing guidelines and common connections pages, then stripping HTML to extract plain text. The printing page specifies standard slicer settings, ironing-based stack printing as the recommended approach, a PLA/PETG multi-material alternative, and z-axis scaling to compensate for shrinkage on tall MultiBins. The output was truncated at 5000 characters, so the common-connections content beyond the header was not shown.

## Facts
- Downloaded https://docs.multibuild.io/beginner-section/printing-guidelines to /tmp/hermes-verify-printing.html and .../common-connections to /tmp/hermes-verify-connections.html using curl -sL --max-time 30
- python3 script stripped script/style tags and HTML markup, collapsed whitespace, printed first 5000 chars of visible text
- Printing page text length: 4211 chars
- Default settings: 0.4 mm nozzle, Matte PLA (stronger than regular PLA), 3 perimeter walls, 0.2 mm layer height, 15% infill, no supports, printer default otherwise
- Parts designed with 0.25 mm tolerance and overhangs as close to 45 degrees as possible (sometimes 50-60); print orientation as provided in files; files must be .STL
- Ironing stack printing is recommended: parts printed on top of each other with 0.2 mm gap, ironing enabled for top surfaces, seam position "random" optional for strength; test file at https://than.gs/m/977033
- Multi-material stack printing fallback: PLA + PETG, split by objects, swap materials, match PETG plate temp to PLA, PETG flow ratio between 1 and 1.3 (1.1 worked best on Bambu Lab); slower and requires multi-material printer; manual pause not suggested
- Material shrinkage affects tall parts, notably MultiBins taller than 2 cells (100 mm); fix by scaling z-axis up using the material's shrinkage percentage

## Concepts
- 3D printing settings
- stack printing
- ironing
- multi-material printing
- PLA/PETG
- material shrinkage
- HTML text extraction
- curl documentation fetch

## Files
- `/tmp/hermes-verify-printing.html`
- `/tmp/hermes-verify-connections.html`

_Importance: 3 · Confidence: 1_
