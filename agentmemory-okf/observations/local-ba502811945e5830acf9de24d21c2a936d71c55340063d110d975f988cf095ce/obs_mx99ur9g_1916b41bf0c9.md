---
type: file_edit
title: Patch flood-fill to exclude backing region in gallery-black-inlay.php
description: Added bounding-box tracking and dominant-region removal to inlay detection
resource: agentmemory://observation/obs_mx99ur9g_1916b41bf0c9
tags: ["flood fill", "inlay detection", "backing region exclusion", "bounding box heuristic", "file_edit"]
timestamp: 2026-12-04T17:42:54.340012+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

A patch modified the embedded JavaScript flood-fill logic to compute per-region bounding boxes and identify a dominant "backing" field. When a large frame-spanning enclosed region contains smaller regions, it is stripped so only genuine inlay areas get colored, while the backing stays black.

## Facts
- File: /tmp/hermes-verify-carlton.1vZckvzA/gallery-black-inlay.php (patch tool, success)
- Flood-fill region detection now tracks xmin/xmax/ymin/ymax per region and stores regionBounds alongside regions
- Added backing-region heuristic: a region spanning at least 80% of width and height, covering at least 25% of pixels, containing another region, and at least 2x the size of the next largest region is removed
- Backing removal prevents a closed panel border from being mistaken for an inlay; smaller enclosed regions remain colored
- Error message changed to 'No enclosed inlay regions detected' and thrown when regions array is empty after backing removal

## Concepts
- flood fill
- inlay detection
- backing region exclusion
- bounding box heuristic

## Files
- `/tmp/hermes-verify-carlton.1vZckvzA/gallery-black-inlay.php`

_Importance: 6 · Confidence: 1_
