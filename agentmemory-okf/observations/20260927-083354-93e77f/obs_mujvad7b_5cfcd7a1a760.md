---
type: CommandRun
title: Grep colour/fill patterns in Affinity SDK tests
description: Ran in /tmp/affinity-sdk searching tests/*.js for createRGBA8/createRGBAuf and fill descriptor usage
resource: agentmemory://observation/obs_mujvad7b_5cfcd7a1a760
tags: ["RGBA8 channel ordering", "FillDescriptor.createSolid", "Colour.createRGBA8", "BlendMode", "commandrun"]
timestamp: 2026-09-27T13:41:29.298226+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

A terminal grep searched test files in /tmp/affinity-sdk to map how colours and fill descriptors are constructed. Results show Colour.createRGBA8(new RGBA8(...)) with varying channel orders (r,g,b,a), (g,b,a,r), (b,a,r,g), and FillDescriptor.createSolid used for brush/line/trans fills with blend modes. This reveals the test conventions for RGBA8 colour creation and fill assignment across the SDK's test suite.

## Facts
- Command searched tests/*.js for createRGBA8|createRGBAuf and brushFillDescriptor|FillDescriptor.createSolid|Colour.
- tests/addNodeTests.js:437,486 use Colour.createRGBA8(new RGBA8(r,g,b,a))
- tests/addNodeTests.js:441,445 use Colour.createRGBA8(new RGBA8(g,b,a,r)) and new RGBA8(b,a,r,g) channel permutations
- tests/polyCurveNodeTests.js:115,117,119,158,160 use FillDescriptor.createSolid(Colour.createRGBA8(...), BlendMode)
- Brush/line/trans fills set via FillDescriptor.createSolid(colour, BlendMode.Normal | BlendMode.ColourBurn)
- Other tests use SVG11 named colours (blue, green, red, tan) with FillDescriptor.createSolid

## Concepts
- RGBA8 channel ordering
- FillDescriptor.createSolid
- Colour.createRGBA8
- BlendMode

## Files
- `tests/addNodeTests.js`
- `tests/polyCurveNodeTests.js`
- `tests/containerNodeTests.js`
- `tests/curveNodeTests.js`
- `tests/curveTests.js`
- `tests/diffusionFillTests.js`

_Importance: 5 · Confidence: 1_
