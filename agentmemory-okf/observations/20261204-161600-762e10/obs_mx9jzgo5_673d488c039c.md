---
type: CommandRun
title: SVG/raster manifest audit executed on pve.local
description: Remote verification script copied to /tmp and run over 113 entries
resource: agentmemory://observation/obs_mx9jzgo5_673d488c039c
tags: ["SVG validation", "raster-vector peer matching", "manifest SHA256 audit", "SVG contour geometry", "commandrun"]
timestamp: 2026-12-04T22:26:30.053956+00:00
source: agentmemory
session_id: 20261204_161600_762e10
importance: 5
confidence: 1
---
# Summary

The remote verification script was copied to pve.local:/tmp and run with python3 against the SVG/raster audit manifest. It completed all 113 entries without errors, though most results were red for contour, raster/vector peer, and geometry validation issues.

## Facts
- Manifest SHA256 817915a1e918b4db8bac3de1fad6fa8e0ccf8acd2fad51b3b833e83194045775 with entries 113 and results 113.
- Status by extension: .svg red 53, .jpg red 34, .svg no_issue_detected 4, .bmp red 1, .png red 19, .jpg peer 2; totals are 107 red, 4 no_issue_detected, 2 peer.
- Reason counts: invalid_self_intersecting_or_zero_area_contours 48, raster_not_cut_vector 56, multiple_vector_peers_ambiguous 9, open_contours 7, enclosing_border_unverified_incomplete_geometry 12, clip-path_unverified 2, unsupported_elements:clipPath 2, style_opacity_unverified 1, style_stroke-opacity_unverified 1, no_same_directory_same_stem_vector_peer 45, embedded_or_external_raster_image 4, referenced_use_unverified 4, unsupported_elements:image,use 4, no_vector_geometry 4, no_valid_closed_contours 4, enclosing_border_and_internal_pockets_not_demonstrated 1, no_internal_closed_contours_demonstrated 2, peer_requires_independent_screening_and_visual_correspondence 2, degenerate_contours 6.
- Peers identified for Biomorphic/224-10, Biomorphic/224-11, Biomorphic/224-16, Biomorphic/224-2 and Biomorphic/224-7 with .dxf plus .svg peers; Tree_Art/224-12 had .dxf only, Tree_Art/224-15, Tree_Art/224-19, Tree_Art/224-20 and Tree_Art/224-6 had .dxf plus .svg, and Tree_Art/224-23 had .svg only.
- Passing files: Floral/Lotus_Flower/lotus middle-1.svg, Floral/Lotus_Flower/lotus middle.svg, MonsteryPodkladki/monsterypodkladki-2.svg and MonsteryPodkladki/monsterypodkladki-4.svg.
- Invalid examples: Biomorphic/224-1.svg invalid_contours 1 closed_valid_contours 99; Biomorphic/224-10.svg invalid 3 valid 235; Biomorphic/224-11.svg invalid 18 valid 470; Biomorphic/224-14.svg invalid 10 valid 258 open 3; Biomorphic/224-16.svg invalid 8 valid 229; Biomorphic/224-2.svg invalid 2 valid 263; Biomorphic/224-5.svg invalid 9 valid 143; Biomorphic/224-7.svg invalid 11 valid 215; all listed had degenerate_contours 0.
- The script exited with code 0 and errors was empty.

## Concepts
- SVG validation
- raster-vector peer matching
- manifest SHA256 audit
- SVG contour geometry

## Files
- `/tmp/hermes-verify-panel-audit-other-check-v2.py`

_Importance: 5 · Confidence: 1_
