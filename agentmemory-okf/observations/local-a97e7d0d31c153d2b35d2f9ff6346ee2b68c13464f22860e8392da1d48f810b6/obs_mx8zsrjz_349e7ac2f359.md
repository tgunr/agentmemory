---
type: CommandRun
title: Live site smoke test on carltoncrafted.com gallery
description: Verified nav links, category cards, thumbnails, and DXF downloads all return 200
resource: agentmemory://observation/obs_mx8zsrjz_349e7ac2f359
tags: ["DXF gallery", "smoke test", "thumbnail serving", "file download pipeline", "commandrun"]
timestamp: 2026-12-04T13:01:25.247272+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 5
confidence: 1
---
# Summary

Ran a six-step smoke test against the live carltoncrafted.com site covering homepage nav, subpage nav, gallery category cards and thumbnails, category page design tiles with download links, a thumbnail fetch, and a DXF file download. All requests returned HTTP 200 with correct content types and valid DXF data, confirming the gallery and download pipeline are working end-to-end.

## Facts
- Homepage nav links to designs/ correctly
- Subpage (aboutus) nav links to ../designs/ correctly
- Gallery shows category cards with category links (?cat=Art_Nouveau, ?cat=Baroque) and thumbnails at /panels/thumbs/
- Category page renders design tiles with data-dl download attributes pointing to /panels/source/
- Thumbnail fetch: HTTP 200, image/png, 118326 bytes
- DXF download fetch: HTTP 200, image/vnd.dxf, 1951621 bytes, valid DXF content (SECTION/HEADER/ACADVER AC1021)

## Concepts
- DXF gallery
- smoke test
- thumbnail serving
- file download pipeline

## Files
- `/tmp/dl-test.dxf`

_Importance: 5 · Confidence: 1_
