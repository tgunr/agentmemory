---
type: CommandRun
title: Browser inlay algorithm run on manifest of DXF PNG images
description: Processed 12+ images; most succeeded, two fallbacks (ambiguous background, blank)
resource: agentmemory://observation/obs_mx9ajgqz_908437fc3880
tags: ["inlay detection", "connected components", "background region selection", "depth classification", "DXF PNG preprocessing", "commandrun"]
timestamp: 2026-12-04T18:02:07.115866+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

The browser inlay algorithm was run against the manifest after preparing grayscale raw inputs. Most images succeeded with a single background region and depth-4 inlay selections; two failed with fallbacks due to ambiguous background (46 candidates) and blank input. The run completed in under a second per image.

## Facts
- Command: python prepare_node.py then node browser_algorithm.cjs manifest.json
- 12 images converted to grayscale raw, all opaque monochrome samples
- 1.dxf.png: ok, 293 light / 115 ink / 121 valid regions, depths {2:1,4:120}, bg id 2 area 164535 bbox [12,22,377,742], selected 120 (24.71%), largest [14341,5281,3314], 31.9ms
- 10.dxf.png: ok, 237 light / 141 ink / 162 valid, depths {2:1,4:161}, selected 161 (28.74%), largest [3864,3773,3459], 15.7ms
- 11.dxf.png: ok, 362 light / 186 ink / 215 valid, depths {2:1,4:214}, selected 214 (20.20%), largest [3069,2401,2097], 9.3ms
- 12.dxf.png: ok, 81 light / 74 ink / 73 valid, depths {2:1,4:72}, selected 72 (48.82%), largest [55534,47745,1779], 6.8ms
- 13.dxf.png: ok, 878 light / 170 ink / 219 valid, depths {2:1,4:218}, selected 218 (23.02%), largest [2250,2235,2192], 9.8ms
- others/Circular__e101.dxf.png: ok, 54 light / 26 ink / 29 valid, depths {2:1,4:28}, selected 28 (13.34%), largest [2250,2182,2177], 4.6ms
- others/Layered__Panel1__Panel1.dxf.png: fallback "no unique background region", 608 light / 89 ink / 190 valid, depths {2:46,4:144}, 46 bg candidates, 5.1ms
- others/MonsteryPodkladki__monsterypodkladki.dxf.png: fallback "blank", 0.4ms
- prototypes/synthetic/nesting.png: ok, 5 light / 4 ink / 4 valid, depths {2:1,4:2,6:1}, selected 2 (28.95%), largest [10962,7565], 1.5ms
- prototypes/synthetic/large_inlay.png: ok, 3 light / 2 ink (output truncated)
- Output truncated; remaining image results not captured

## Concepts
- inlay detection
- connected components
- background region selection
- depth classification
- DXF PNG preprocessing

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/prepare_node.py`
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/browser_algorithm.cjs`
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/raw/manifest.json`

_Importance: 5 · Confidence: 1_
