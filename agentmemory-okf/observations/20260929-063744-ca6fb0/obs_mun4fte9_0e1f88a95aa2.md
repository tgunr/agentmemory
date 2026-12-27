---
type: file_edit
title: Added find_symmetry_axis function to dxf-colorize
description: New mirror-symmetry detection from shape centroids
resource: agentmemory://observation/obs_mun4fte9_0e1f88a95aa2
tags: ["symmetry detection", "centroid mirroring", "DXF colorize", "file_edit"]
timestamp: 2026-09-29T20:20:58.639724+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 6
confidence: 1
---
# Summary

A new find_symmetry_axis function was added before assign() in dxf-colorize. It detects a mirror-symmetry axis by area-weighted centroid center, coarse-to-fine angular search, and centroid mirroring with size matching. Returns axis point, unit vector, and match count, or None if insufficient matches.

## Facts
- File edited: /Users/davec/usr/bin/dxf-colorize
- Added function find_symmetry_axis(items, tol=0.04, area_tol=0.25, coarse_bins=36)
- Computes area-weighted center from item centroids and areas
- For each candidate axis, mirrors centroids and matches same-size shapes within tol * drawing diagonal
- Coarse search over coarse_bins angles (0 to pi), then refines +-5 deg in 1 deg steps
- Returns ((cx, cy), (ux, uy), matched) or None when fewer than max(4, n//2) shapes match
- Thresholds: distance tol 0.04 of diagonal, area tolerance 0.25 relative

## Concepts
- symmetry detection
- centroid mirroring
- DXF colorize

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 6 · Confidence: 1_
