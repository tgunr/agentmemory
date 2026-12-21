---
type: CommandRun
title: Explored SVG11 colour class and RGBA8 creation patterns in colours.js
description: Ran grep/sed in /tmp/affinity-sdk to inspect SVG11 class and test Colour construction
resource: agentmemory://observation/obs_mujvhjwb_e9e94531dda2
tags: ["SVG11 color keywords", "RGBA8 colour creation", "W3C color specifications", "commandrun"]
timestamp: 2026-09-27T13:47:04.566368+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 4
confidence: 1
---
# Summary

Inspected the SVG11 colour keyword class in colours.js and confirmed how tests construct Colours from RGBA via Colour.createRGBA8(new RGBA8(...)). This establishes the existing colour keyword and construction patterns used across the affinity-sdk codebase.

## Facts
- colours.js line 360 defines class SVG11 referencing https://www.w3.org/TR/SVG11/types.html#ColorKeywords
- SVG11 exposes static getters (aliceblue, antiquewhite, ...) returning RGBA8 values; line 807-810 enumerates its properties; line 1151 exports it via module.exports.SVG11
- Tests build Colour from RGB using Colour.createRGBA8(new RGBA8(r, g, b, a)) in tests/useCases.js:132 and tests/polyCurveNodeTests.js (lines 115-160)
- Only colours.js contains "createRGBA" among *.js files in the project root

## Concepts
- SVG11 color keywords
- RGBA8 colour creation
- W3C color specifications

## Files
- `/tmp/affinity-sdk/colours.js`
- `/tmp/affinity-sdk/tests/useCases.js`
- `/tmp/affinity-sdk/tests/polyCurveNodeTests.js`

_Importance: 4 · Confidence: 1_
