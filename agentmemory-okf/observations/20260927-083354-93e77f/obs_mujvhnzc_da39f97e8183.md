---
type: CommandRun
title: RGBA8 factory function located in colours.js
description: Exploring Colour module usage across Affinity SDK source and tests
resource: agentmemory://observation/obs_mujvhnzc_da39f97e8183
tags: ["Colour module RGBA8 factory function", "LogicalNode brushFillDescriptor setter", "PolyCurve node definition in useCases tests", "commandrun"]
timestamp: 2026-09-27T13:47:09.861913+00:00
source: agentmemory
session_id: 20260927_083354_93e77f
importance: 5
confidence: 1
---
# Summary

A grep located the RGBA8 constructor at colours.js:276; it is a thin factory over Colour.createRGBA8 with a default alpha of 255. The command also inspected useCases.js to see how Colour and RGBA8 are consumed in tests, and nodes.js to find the brushFillDescriptor setter on LogicalNode. This confirms RGBA8 is not a class but a function in the Colour module.

## Facts
- common.js does not exist in /tmp/affinity-sdk
- colours.js line 276 defines `function RGBA8(r, g, b, alpha)` which defaults alpha to 255 and delegates to `Colour.createRGBA8({r, g, b, alpha})`
- `RGB16` is defined immediately after RGBA8 in colours.js, calling `Colour.createRGBA16` with alpha 65535
- tests/useCases.js around lines 100-140 shows PolyCurve node construction and `UseCaseCyaniseLowLuminosity` using `Colour.createRGBA8(px)` to read pixel colours
- nodes.js defines `set brushFillDescriptor(fillDescriptorOrColour)` on LogicalNode, assigning to `this.brushFillInterface.currentDescriptor`

## Concepts
- Colour module RGBA8 factory function
- LogicalNode brushFillDescriptor setter
- PolyCurve node definition in useCases tests

## Files
- `/tmp/affinity-sdk/colours.js`
- `/tmp/affinity-sdk/tests/useCases.js`
- `/tmp/affinity-sdk/nodes.js`

_Importance: 5 · Confidence: 1_
